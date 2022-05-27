PP-YOLOE：高精度SOTA目标检测模型
PP-YOLOE根据不同应用场景设计了s/m/l/x，4个尺寸的模型来支持不同算力水平的硬件，无论是哪个尺寸，精度-速度都超越当前所有同等计算量下的YOLO模型！
性能卓越：具体来说，PP-YOLOE-l在COCO test-dev上以精度51.4%，TRT FP16推理速度149FPS的优异数据，相较YOLOX，精度提升1.3%，加速25%；相较YOLOv5，精度提升0.7%，加速26.8%。训练速度较PP-YOLOv2提高33%，大幅降低模型训练成本。
部署友好：与此同时，PP-YOLOE在结构设计上避免使用如deformable convolution或者matrix nms之类的特殊算子，使其能轻松适配更多硬件。当前已经完备支持NVIDIA V100、T4这样的云端GPU架构以及如Jetson系列等边缘端GPU和FPGA开发板。

PP-YOLOE完整代码实现：
https://github.com/PaddlePaddle/PaddleDetection/tree/release/2.4/configs/ppyoloe

超越YOLOv5！0.7M超轻量，又好又快！这个目标检测开源项目全面升级！
https://mp.weixin.qq.com/s?__biz=MzUxNjcxMjQxNg==&mid=2247544630&idx=1&sn=f458430af8ca5716c6480c2403f4b8e6&chksm=f9a15db9ced6d4afb6e6d6d3f2decf3e232a02a9ca345e3e4eadd2c90813e7ca980afbae0e3d&mpshare=1&scene=1&srcid=0416OUR6ivTsK0OQ2RcFcKxy&sharer_sharetime=1650044922020&sharer_shareid=27659cfc69b2d1e23cce8713b78021ba&version=4.0.6.6516&platform=win#rd

https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&mid=2247575923&idx=2&sn=b4814d29d7a3212abd6d4722e1446806&chksm=e8d11e01dfa697176a2c529b8cfae4bd08129549b40a3328f0ca3e54422c62f1770604da81ff&mpshare=1&scene=1&srcid=0428TYH9hmpJ0E7L5hS5HhP2&sharer_sharetime=1619601017941&sharer_shareid=040ce859203a3ad6dcf8281210787564&version=3.1.7.3005&platform=win#rd

