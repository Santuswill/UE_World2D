---
title: "Occlusion Regions & Showing Occluded Characters"
chapter: 2
order: 7
section: "2.7"
permalink: /rendering-and-visuals/occlusion-regions-and-showing-occluded-characters/
---

Enable Show When Occluded on the character. Choose an Occluded Opacity that keeps the covered part recognizable. On scenery that should cover a character, enable Occludes World2D. First test with one character walking behind one opaque object.

An Image Occlusion Region is useful when only part of a picture should cover the character, such as the roof of a house. Paint that part and test both edges. On a character assembled from multiple visual components, turn off Occludes World2D on pieces that should never act as cover for each other.

<p class="illustration" id="fig-2.7-01" lang="zh-CN"><code class="figure-id">FIG-2.7-01</code> （建议配图：在一张房屋图片上显示屋顶遮挡掩膜和角色走到屋顶后方的效果。）</p>
