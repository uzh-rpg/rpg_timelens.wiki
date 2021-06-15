<center>
    <h1 style="line-height: 30px;">Time Lens: Event-based Video Frame Interpolation</h1>
</center>

<p align="center">
  <a href="https://youtu.be/dVLyia-ezvo">
    <img src="assets/timelens_yt_thumbnail_icon.png" alt="TimeLens" width="500"/>
  </a>
</p>

<h2>Description</h2>

State-of-the-art frame interpolation methods generate intermediate frames by inferring object motions in the image from consecutive key-frames. In the absence of additional
information, first-order approximations, i.e. optical flow, must be used, but this choice restricts the types of motions that can be modeled, leading to errors in highly dynamic
scenarios. Event cameras are novel sensors that address this limitation by providing auxiliary visual information in the blind-time between frames. They asynchronously
measure per-pixel brightness changes and do this with high temporal resolution and low latency. Event-based frame interpolation methods typically adopt a synthesis-based approach,
where predicted frame residuals are directly applied to the key-frames. However, while these approaches can capture non-linear motions they suffer from ghosting
and perform poorly in low-texture regions with few events. Thus, synthesis-based and flow-based approaches are complementary. In this work, we introduce Time Lens, a novel
indicates equal contribution method that leverages the advantages of both. We extensively evaluate our method on three synthetic and two real benchmarks where we show an up to 5.21 dB improvement
in terms of PSNR over state-of-the-art frame-based and event-based methods. Finally, we release a new large-scale dataset in highly dynamic scenarios, aimed at pushing the
limits of existing methods.

<h3>Citing</h3>
If you use this work in your research, please cite the following paper:

|||
|---|---|
|<img src="assets/timelens_thumbnail.png" alt="Time Lens: Event-based Video Frame Interpolation"  width="150"/>|<p>S.Tulyakov*, D. Gehrig*, S. Georgoulis, J. Erbach, M. Gehrig, Y. Li, D. Scaramuzza</p><p><b>Time Lens: Event-based Video Frame Interpolation</b></p><p>IEEE Conference on Computer Vision and Pattern Recognition, 2021.</p>[PDF](http://arxiv.org/abs/2106.07286) - [Video](https://youtu.be/dVLyia-ezvo) - [Code](https://github.com/uzh-rpg/rpg_timelens) - [Slides](assets/slides.pdf)|
|||


## Evaluation Code

Code for evaluation can be downloaded after filling out [this form](http://rpg.ifi.uzh.ch/timelensdownload.html).

## High Speed Event and RGB (HS-ERGB) dataset
The test High Speed Event and RGB (HS-ERGB) dataset used in our paper [Time Lens: Event-based Video Frame Interpolation](http://arxiv.org/abs/2106.07286) can also be downloaded after filling out [this form](http://rpg.ifi.uzh.ch/timelensdownload.html).

<p align="center">
  <a href="https://youtu.be/dVLyia-ezvo">
    <img src="assets/hsergb_preview.gif" alt="TimeLens"/>
  </a>
</p>

## Gallery
For more examples, visit our [project page](http://rpg.ifi.uzh.ch/timelens).
<p align="center">
<img src="assets/coke.gif" alt="TimeLens"/>
<img src="assets/paprika.gif" alt="TimeLens"/>
<img src="assets/pouring.gif" alt="TimeLens"/>
<img src="assets/water_bomb_floor.gif" alt="TimeLens"/>
<img src="assets/water_bomb_air.gif" alt="TimeLens"/>
<img src="assets/tomatoes.gif" alt="TimeLens"/>
<img src="assets/redbull.gif" alt="TimeLens"/>
<img src="assets/juggling.gif" alt="TimeLens"/>
<img src="assets/pan.gif" alt="TimeLens"/>
</p>