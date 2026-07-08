# THEMIS Navigation Plugins

THEMIS 自主导航系统插件集合，包含 MPPI GPU 控制器、行为树、逃逸障碍物恢复行为等。

## 目录结构

```
├── nav2_custom_plugins/   # Nav2 自定义插件包
│   ├── include/           # 头文件
│   ├── src/               # 源文件（含 CUDA GPU kernel）
│   ├── behavior_trees/    # 行为树 XML
│   ├── docs/              # 文档
│   ├── CMakeLists.txt
│   ├── package.xml
│   └── plugins.xml
├── mppi_benchmark/        # MPPI CPU vs GPU 性能对比 benchmark
│   ├── include/           # 头文件
│   ├── src/               # Benchmark 源文件
│   ├── CMakeLists.txt
│   └── package.xml
└── nav_launch/config/     # 导航启动配置
    └── themis_navigation.yaml
```

## 插件列表

| 插件 | 类型 | 描述 |
|------|------|------|
| `mppi_gpu_controller` | Controller | GPU 加速的 MPPI 控制器，支持 CUDA 并行轨迹采样与代价评估 |
| `mppi_controller` | Controller | CPU 版 MPPI 控制器 |
| `mpc_controller` | Controller | MPC 控制器 |
| `escape_obstacle` | Recovery | 逃逸障碍物恢复行为 |
| `adaptive_progress_checker` | Progress Checker | 自适应进度检测器 |
| `is_progress_diagnosis` | Progress Checker | 进度诊断 |
| `costmap_reader` | Costmap Topic | 代价地图读取器 |

## 分支说明

- `20260708-可行` — 2026-07-08 可行版本快照

## 依赖

- ROS 2 Humble
- Nav2
- CUDA Toolkit (for GPU controller)
- Eigen3
- OpenMP

## 构建

```bash
colcon build --packages-select nav2_custom_plugins mppi_benchmark --symlink-install
```
