From Jochen Weber via email to @jpyles - 12/16/16

```
% create new VOI file
voi = xff('new:voi');

% import a NII file into the VOI object
voi.ImportClusters(NIIFILENAME, struct('labels', FREESURFER_LABELS_TXTFILENAME, 'sepclus', true, 'sort', 'value'));

% save VOI file
voi.SaveAs(VOI_TARGET_FILENAME);
```
with replacing the all-caps words with the inputs you need (scriptable).

As for the highlighting... NeuroElf doesn't highlight voxels when selecting a cluster, but you can paint them on a VMR (e.g. for checking that it worked):

1. Import the NII file (of the brain) into a VMR using File -> Import Analyze to VMR...
2. Import the clusters into the GUI (as before)
3. Select the cluster(s) of interest
4. Click the top button (mark VOI voxels) in the interface, and choose a color code (e.g. 240), with resolution 1

The selected cluster(s) will then be highlighted (make sure to NOT save the VMR, otherwise the highlighted voxels will be permanently colored!)