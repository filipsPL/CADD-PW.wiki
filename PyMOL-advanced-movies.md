- Movie -> ray trayce frames

---------

- `viewport 390,390` - initial, potem larger

- Scene->Store->F1
- Type zoom i. 200 to zoom on the ligand
- Scene->Store->F2
- Movie->Program->Scene Loop->Y-Rock->4 Seconds Each

-------

- Movie - program -state loop
- File - save movie as: `movie.png`
- `avconv -r 30 -i movie%4d.png test.mp4`
- lub `mencoder -ovc x264 -x264encopts preset=slow -mf fps=30:type=png 'mf://*.png' -o film1.mp4`
