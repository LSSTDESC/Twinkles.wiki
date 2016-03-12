```
[serenity 100visits] imageDifferenceWinter2013.py output --id visit=840 filter=r raft=2,2 sensor=1,1 --templateId visit=870
```

Didn't work for me because my I didn't have visits `840` and `870`.  

Oh, right.  These visits, 840 and 870, were for the test run.  I'm running on the 100-visit subsample of the Run1.

I instead used `195056` and `185870`

```
[serenity 100visits] imageDifference.py  output --id visit=195056 filter=r raft=2,2 sensor=1,1 --templateId visit=185870 --clobber-config
/usr/local/lib/python2.7/site-packages/matplotlib/font_manager.py:273: UserWarning: Matplotlib is building the font cache using fc-list. This may take a moment.
  warnings.warn('Matplotlib is building the font cache using fc-list. This may take a moment.')
: Config override file does not exist: '/Users/wmwv/local/lsst/obs_lsstSim/config/imageDifference.py'
: Config override file does not exist: '/Users/wmwv/local/lsst/obs_lsstSim/config/lsstSim/imageDifference.py'
: input=/Users/wmwv/tmp2/Twinkles/run1/100visits/output
: calib=None
: output=None
CameraMapper: Loading registry registry from /Users/wmwv/tmp2/Twinkles/run1/100visits/output/_parent/registry.sqlite3
CameraMapper: Loading registry registry from /Users/wmwv/tmp2/Twinkles/run1/100visits/output/_parent/registry.sqlite3
imageDifference: Processing OrderedDict([('visit', 195056), ('filter', 'r'), ('raft', '2,2'), ('sensor', '1,1')])
imageDifference.getTemplate: Using skyMap tract 0
imageDifference.getTemplate: Assembling 1 coadd patches
imageDifference.getTemplate: exposure dimensions=(4000, 4072); coadd dimensions=(2842, 2809)
imageDifference.getTemplate: Reading patch {'patch': '0,0', 'datasetType': 'deepCoadd_sub', 'bbox': Box2I(Point2I(583, 587), Extent2I(2842, 2809)), 'tract': 0}
: Empty WCS extension, using FITS header
imageDifference: Source selection via src product
imageDifference FATAL: Failed on dataId=OrderedDict([('visit', 195056), ('filter', 'r'), ('raft', '2,2'), ('sensor', '1,1')]): doSelectSources=True and kernelSourcesFromRef=False,but template sources not available. Cannot match science sources with template sources. Run process* on data from which templates are built.
Traceback (most recent call last):
  File "/Users/wmwv/lsstsw/stack/DarwinX86/pipe_base/2016_01.0-5-ge9114b5+2/python/lsst/pipe/base/cmdLineTask.py", line 327, in __call__
    result = task.run(dataRef, **kwargs)
  File "/Users/wmwv/lsstsw/stack/DarwinX86/pipe_base/2016_01.0-5-ge9114b5+2/python/lsst/pipe/base/timer.py", line 118, in wrapper
    res = func(self, *args, **keyArgs)
  File "/Users/wmwv/lsstsw/stack/DarwinX86/pipe_tasks/2016_01.0-18-gb657782+1/python/lsst/pipe/tasks/imageDifference.py", line 354, in run
    "which templates are built.")
RuntimeError: doSelectSources=True and kernelSourcesFromRef=False,but template sources not available. Cannot match science sources with template sources. Run process* on data from which templates are built.
```

Simon Krughoff suspects getCoaddTemplate is not returning sources.  MWV will investigate.

Simon says that one needs to re-target `getTemplate` to `GetCalexpAsTemplateTask`, which is one of the things `imageDifferenceWinter2013.py` does.
https://github.com/DarkEnergyScienceCollaboration/Twinkles/issues/180

Need to get the reference catalog, somewhat to my surprise.  I wouldn't have thought it necessary.

```
rsync mwv@ki-ls09.slac.stanford.edu:/nfs/farm/g/lsst/u1/users/tonyj/and.tar.gz .
tar xvzf and.tar.gz
setup -r and_files_0229 astrometry_net_dat
```