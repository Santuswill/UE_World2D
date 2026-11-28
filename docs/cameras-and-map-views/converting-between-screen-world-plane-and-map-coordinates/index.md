---
title: "Converting Between Screen, World, Plane & Map Coordinates"
chapter: 11
order: 5
section: "11.5"
permalink: /cameras-and-map-views/converting-between-screen-world-plane-and-map-coordinates/
---

World positions use Unreal’s three axes. A plane position keeps the two coordinates used by the scene. Screen positions belong to a particular view. A point inside a minimap belongs to the map widget’s own local geometry.

For an aim point, use Screen To World on the active camera and check the returned success flag. For a minimap click, convert the pointer to widget-local coordinates and use Map To World. Pass the actual width and height of the map widget as Pixel Size. Passing the size of the entire game window would stretch the result. Use the matching inverse, World To Screen or World To Map, to check the round trip at an off-center point.
