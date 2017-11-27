### Errors 11/22/17

```
 /Applications/freesurfer/bin/mri_surf2surf --srcsubject fsaverage --trgsubject STS1 --hemi lh --sval-annot /Applications/freesurfer/subjects/fsaverage/label/lh.BA --tval /Applications/freesurfer/subjects/STS1/label/lh.BA.annot: Trace/breakpoint trap
-------------------------------------------------------------------------------
Current atlas (annotation file)
/Applications/freesurfer/subjects/STS1/label/lh.BA.annot
-------------------------------------------------------------------------------
Annotation file cannot be opened
Output argument "vertices" (and maybe others) not assigned during call to "read_annotation".

Error in fsSurf2BV>makePoiFromAnnot (line 208)
[vertices, label, colortable] = read_annotation(inAnnotFileName);

Error in fsSurf2BV>processSubject (line 178)
        makePoiFromAnnot(fnAnnot, fnPoi, v, Cfg)

Error in fsSurf2BV (line 89)
    processSubject(subjName, Cfg)
```