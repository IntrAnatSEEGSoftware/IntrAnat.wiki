Welcome to the IntrAnat wiki!

## A software to visualize electrodes implantation on image data and prepare database for group studies.

* Multimodality and electrode implantation with 3D display and easy co-registration between modalities. (MRI : T1, T2, FLAIR, fMRI, DTI; CT ; PET)

* Semi-automatic estimation of the volume of resection

* Importation of SEEG files (for now only .TRC, [Micromed](http://www.micromed.eu/en-us/)©)

* Display of cortico-cortical evoked potential mapping

* Automatic exportation of "dictionaries" containing the information of contact positions in the native and MNI coordinate systems, associated parcels in different atlas (MarsAtlas, Destrieux – Freesurfer, Brodmann, AAL, etc.), white/grey matter labeling, and resection labeling.

* Automatic exportation of dictionaries containing the total volume of the resection and percentage of MarsAtlas or Destrieux parcels which have been considered by the resection (for now only assumes no brain deformation due to the resection).

* Display of Epileptogenicity maps coregistered with other modalities (all statistical maps registered in the T1 pre space are loadable).

* groupDisplay can be used to visualize electrode contacts from many patients over images in the MNI referential and to research patients according to different keywords.


IntranatElectrodes software is based on [Brainvisa](http://brainvisa.fr/web/index.html), [Morphologist](http://brainvisa.fr/web/morphologist.html) and [Cortical Surface](http://meca-brain.org/software/marsatlas/). It uses [ANTs](http://stnava.github.io/ANTs/) and [spm12](http://www.fil.ion.ucl.ac.uk/spm/software/spm12/) for multimodality coregistration and [spm12](http://www.fil.ion.ucl.ac.uk/spm/software/spm12/) for estimation of the deformation field to convert into MNI Space. It needs for now a Matlab license to run the normalisation and groupDisplay interface. 

## How to install: