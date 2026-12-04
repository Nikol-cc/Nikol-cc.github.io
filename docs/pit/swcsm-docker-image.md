---
description: 在 OK3568 上把已编译的 swcsm.ko 打进 ARM64 Docker 镜像，核对离线标签，并区分文件校验与驱动加载验证
---

# OK3568：把 swcsm 驱动打进 Docker 离线镜像

在 OK3568（ARM64）上部署 `watchman-hsm` 时，初始化脚本导入了旧的 tar 包，却用新版本标签创建容器。Docker 在本地找不到目标标签，随后尝试访问 Docker Hub，最终报 DNS 超时。把离线包、导入后的标签和启动配置对应起来，再将板端用的 `swcsm.ko` 固定到镜像里，部署时就可以随镜像分发驱动。

## 从日志定位版本错配

| 检查项 | 本次结果 |
| --- | --- |
| 脚本原先加载的文件 | `watchman-hsm-1.0.0-arm64.tar` |
| `docker load` 实际打印的标签 | `watchman-hsm:1.0.0-arm64-ko` |
| 脚本启动时要求的标签 | `watchman-hsm:1.0.1-arm64` |
| 重新确认的底图 | `watchman-hsm:1.0.1-arm64`，`linux/arm64` |

排查离线安装失败时，先看 `docker load` 的 `Loaded image:` 行，再用 `docker image inspect` 检查脚本最终传给 `docker run` 的标签。tar 文件名可以改动，归档内部保存的镜像标签决定了导入结果。

## 打包并校验文件

在包含新版离线包和 `drv/swcsm.ko` 的目录下执行。驱动应由目标固件对应的内核构建产物编译。本次的目标内核是 `4.19.232-rt104`。驱动的编译步骤见 [swcsm 驱动交叉编译与加载验证](./swcsm-cross-compile)。

```sh
(
    set -eu
    base=watchman-hsm:1.0.1-arm64
    image=watchman-hsm:1.0.1-arm64-ko

    docker load -i watchman-hsm-1.0.1-arm64.tar
    platform=$(docker image inspect --format '{{.Os}}/{{.Architecture}}' "$base")
    [ "$platform" = linux/arm64 ] || {
        printf '底图架构不匹配：%s\n' "$platform" >&2
        exit 1
    }

    work=$(mktemp -d)
    cid=
    trap '
        if [ -n "$cid" ]; then docker rm -v "$cid" >/dev/null || :; fi
        rm -f "$work/Dockerfile" "$work/swcsm.ko" "$work/packed.ko"
        rmdir "$work"
    ' EXIT

    cp drv/swcsm.ko "$work/swcsm.ko"
    cat > "$work/Dockerfile" <<'EOF'
FROM watchman-hsm:1.0.1-arm64
COPY swcsm.ko /opt/driver/swcsm.ko
EOF

    docker build -t "$image" "$work"
    cid=$(docker create --entrypoint /bin/true "$image")
    docker cp "$cid:/opt/driver/swcsm.ko" "$work/packed.ko"
    cmp drv/swcsm.ko "$work/packed.ko"
    docker save -o watchman-hsm-1.0.1-arm64-ko.tar "$image"
)
```

`docker create` 只创建容器，紧接着用 `docker cp` 取出镜像里的模块。临时容器没有启动，也没有挂载宿主机的 `.ko`。实际在板端构建成功，`cmp` 通过，导出的离线包约 327 MB。

## 切换初始化脚本

- 启动镜像改为 `watchman-hsm:1.0.1-arm64-ko`，加载文件改为 `watchman-hsm-1.0.1-arm64-ko.tar`。
- 移除对宿主机 `drv/swcsm.ko` 的文件检查，以及它到 `/opt/driver/swcsm.ko` 的单文件挂载。保留这个挂载会遮住镜像里打包好的模块。
- 保留内核版本检查。离线导入成功后，再用 `docker image inspect "$IMAGE"` 确认目标标签存在，通过后才重建原容器。

重跑初始化脚本后，分别检查容器状态和驱动加载日志。

```sh
docker inspect swcs --format '{{.Config.Image}} {{.State.Status}}'
docker logs --tail 80 swcs
```

预期容器使用 `watchman-hsm:1.0.1-arm64-ko` 并处于 `running`。镜像里有正确的文件只是第一层验证。模块最终加载进宿主内核，仍要结合启动日志和板端内核日志确认驱动是否成功加载。此次记录确认到镜像文件校验和离线包导出，切换后的运行结果需要在板端另行验证。

## 可复用的经验

- **先校验本地标签。** 导入成功时也要检查目标标签，避免把脚本想要的版本写成日志里的实际版本。
- **用独立标签区分交付物。** 原始厂商镜像和带板卡驱动的衍生镜像分别打标签，离线 tar 文件名与启动配置同步更新。
- **分开验证打包和加载。** 用 `docker cp` 和 `cmp` 验证镜像内容，再在匹配的目标固件上验证驱动和服务。仅靠镜像的 `linux/arm64` 标签无法判断驱动的内核 ABI 是否匹配。

参考：[Dockerfile COPY](https://docs.docker.com/reference/dockerfile/#copy)、[Docker 绑定挂载](https://docs.docker.com/engine/storage/bind-mounts/#bind-mounting-over-existing-data)、[Linux 外部内核模块](https://docs.kernel.org/kbuild/modules.html)。
