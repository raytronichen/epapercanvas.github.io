---
layout: post
title: "One Album, Every Frame: Introducing Smart Photo Fit for InkJoy"
date: 2026-11-30
lang: en
ref: smart-photo-fit
permalink: /2026/11/30/smart-photo-fit-en/
category: product
tags: [InkJoy, ePaper Frame, Photo Album, Smart Crop, Product Update]
excerpt: What happens when a landscape photo meets a portrait frame? InkJoy Smart Photo Fit lets one album display naturally across frames of different sizes and orientations—without cropping every photo by hand.
---

When you use an ePaper frame for a personal photo album, one problem is almost impossible to avoid: your photos and your frame often have different aspect ratios.

Your phone contains a mix of landscape and portrait photos. Your frames may also come in different sizes and orientations. Put a landscape photo on a portrait frame, and you usually have to choose between heavy cropping and large empty borders.

That leads to a reasonable question:

> Why not let me crop every photo manually?

Manual cropping works well for one photo, but it does not scale well to an entire album. Once an album contains dozens—or hundreds—of photos, and the same album is used on frames with different orientations and resolutions, adjusting every image quickly becomes a chore.

We want the experience to be simpler: **upload one album and let it display naturally on every frame.**

## Let the frame handle the aspect ratio

We have released a demo of Photo Fit in [InkJoy Web Studio](https://studio.inkjoyframe.com). When creating an album slideshow, you can now choose what happens when a photo does not match the frame.

![The same photo shown in Crop, Fit Whole Photo, and Smart modes](/pics/photo-fit/photo-fit-comparison.jpg)
*The same landscape photo on a portrait frame: Crop on the left, Fit Whole Photo in the middle, and Smart on the right.*

Four modes are currently available:

### Smart (default)

InkJoy analyzes the main subject and chooses an appropriate treatment for the photo and frame. It may crop around the subject, add a blurred background, or combine both.

The goal is not simply to fill every pixel. It is to find a useful balance between preserving the subject, keeping the composition natural, and making good use of the frame.

### Crop

The photo fills the entire frame with no empty borders. Some content around the edges may be removed. This works well when the subject is near the center and you prefer a full-screen look.

### Fit Whole Photo

The complete photo remains visible. When its aspect ratio does not match the frame, InkJoy fills the unused area with a blurred background generated from the image.

### Smart Skip

If the photo's orientation is a particularly poor match for the frame, InkJoy skips it and moves to the next image. This is useful for albums containing a large mix of landscape and portrait photos.

![Photo Fit settings in InkJoy Web Studio](/pics/photo-fit/photo-fit-settings.png)
*Choose Smart, Crop, Fit Whole Photo, or Smart Skip for an album slideshow in Web Studio.*

## From adjusting every photo to uploading once

Below is the original image used in the comparison. It is a typical landscape photo with a subject spread across the width. Filling a portrait frame directly would crop away much of the cat's body.

![The original cat photo used in the Photo Fit comparison](/pics/photo-fit/photo-fit-original.jpg)
*The original landscape photo used in the comparison.*

Smart mode tries to identify and preserve the subject, limit unnecessary cropping, and use the background to fill the remaining space. Our aim is to remove the need to rebuild an album for each frame—or think about aspect ratios before every upload.

Photo Fit is currently a demo designed primarily for personal album slideshows. You can try it now at [studio.inkjoyframe.com](https://studio.inkjoyframe.com).

Which approach do you prefer: cropping, keeping the whole photo, or letting the system decide? We would also love to hear what other options you would like us to add.
