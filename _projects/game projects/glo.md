---
layout: page
title: Project Disciple
description: <u><b>Lego-style character generator</b></u><br/><span class="techart">Tech Artist</span><br/><span class="unreal">Unreal</span>, <span class="other">Blueprints</span>, <span class="other">Live Ops</span><br/>September - November 2026
img: assets/img/glo/glotitle.png
importance: 6
category: Game Projects
---

Over 3 months, I designed and implemented a custom character shader to easily generate **over 100 unique characters**.<br/>
This system was created for an upcoming **live operations** game through my university.<br/>
Each character has a customizable hair color, skin color, face texture, & favorite color, and can be generated in three different "stages" (recruit, cadet, agent).<br/>

<hr>
{% include figure.liquid loading="eager" path="assets/img/glo/glo1.png" title="lil guys" %}
<div class="caption">The shader in action!</div>
<hr>
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/glo/glo3.png" title="character mat" %}
        <div class="caption">Generated character material with default values</div>
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/glo/glo4.png" title="character mask" %}
        <div class="caption">RGB channel mask for skin, hair, and favorite color</div>
    </div>
</div>
<hr>
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/glo/glo7.png" title="material settings" %}
        <div class="caption">MaterialInstance settings</div>
    </div>
    <div class="col-sm mt-3 mt-md-0">
        <center>
            <b>Character Shader</b><br/>
        </center>
        - Find character from background DataTable<br/>
        - Query color and face DataTables (Artist Variables below) utilizing this DT info<br/>
        - Set dynamic material instance from returned values<br/>
        - In the shader, utilize mask for different input variables<br/>
        - Eyes perform a "chromakey" to set the color while keeping other face details<br/>
        - All characters have material instances that branch off of a base character material, for easy iteration<br/>
    </div>
</div>
{% include figure.liquid loading="eager" path="assets/img/glo/glo6.png" title="shader" %}
<div class="caption">The complete material</div>
<hr>
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        <center>
            <b>Artist Variables</b><br/>
        </center>
        - Makes changing specific colors/textures much easier for artists<br/>
        - Connected to the main character data table<br/>
        - DataTable of all color information<br/>
        - DataTable of all face IDs and corresponding textures
        {% include figure.liquid loading="eager" path="assets/img/glo/glo9.png" title="dt tunefacepool" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/glo/glo8.png" title="dt tunecolorpool" %}
    </div>
</div>
