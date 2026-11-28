---
title: "Object References, IDs & Metadata"
chapter: 3
order: 9
section: "3.9"
permalink: /prefabs/object-references-ids-and-metadata/
---

An object label helps a person find it. A typed reference identifies the object in a particular <strong class="w2d">Prefab</strong> instance. On a placed guard, expose a Route reference and assign the Route from the same Prefab. Resolve that reference when it is time to patrol.

Store descriptive values on the object under Data. For an inspectable item, put its title, description and picture in one struct. In the click handler, read Get Object Data through the clicked reference. Two copies of the same scene can then report their own clicked objects without a global name search.
