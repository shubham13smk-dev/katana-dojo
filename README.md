# Katana Dojo

An interactive 3D dojo you can explore in the browser: three katana on lacquered altars and an ō-yoroi armour, in a hall with shoji screens, lanterns and a tokonoma alcove.

Drag to orbit, right-drag to pan, scroll to zoom. The buttons along the bottom jump to each display.

Everything was modelled procedurally and lit in Blender, then exported to glTF and rendered with [three.js](https://threejs.org/).

## Files

- `index.html`: the viewer (three.js loaded from a CDN)
- `dojo.glb`: the scene (Draco-compressed glTF)
- `draco_decoder.js`: the Draco mesh decoder

To run it locally, serve this folder over HTTP (for example `python -m http.server`) and open http://localhost:8000. Opening `index.html` straight from disk won't work.
