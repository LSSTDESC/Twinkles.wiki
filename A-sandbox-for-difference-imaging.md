# starting point : redo at lyon + Michael laptop the image difference test

## have lsstsw + obs_lsstsim (see cookbook)

* Installation at Lyon:
* setups (to be done for each new session)
   *  export LSSTSW=/sps/lsst/Library/new/lsstsw
   * export EUPS_PATH=$LSSTSW/stack
   * source $LSSTSW/bin/setup.sh
   * export PATH=/opt/rh/devtoolset-3/root/usr/bin:${PATH}
* get and compile obs_lsstSim (do this only once ... in theory...)
   * git clone https://github.com/lsst/obs_lsstSim.git
   * cd obs_lsstSim
   * git checkout tickets/DM-4302
   * setup -k -r .
   * scons opt=3
   * cd ..
* setup obs_lsstSim 
   * setup -k -r obs_lsstSim

## get images from cookbook + astrometry (gri_dat_tar.gz) + processed
* data are copied on /sps/lsst/data/twinkles
* to copy the .tar file directly from the https address on a file "name"
   * curl "address" "name" 
* processEimage.py input_data/ --id visit=840..879 --output output_data

## get images from twinkles 

## run image difference on Simon's cookbook images
  
$PIPE_TASKS_DIR/bin/imageDifferenceWinter2013.py  output_data --id visit=840 filter=r raft=2,2 sensor=1,1 --templateId visit=870  --clobber-config

 