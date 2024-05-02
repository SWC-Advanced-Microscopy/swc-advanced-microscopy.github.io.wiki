# What is serial section microscopy?
Serial section microscopy is used to image whole brains embedded in agar. 
The face of the sample is alternately imaged and sliced until the whole sample has been acquired. 
The sections are generally discarded after the acquisition is complete. 
The system is not only a labour-saving device, but also produces high-quality 3D data without the distortions which occur when working with slides and manual sectioning. 
Registration of brains to the Allen Atlas is automated and works well for samples that are in good condition. It works best with bright labelling but use of antibodies is not an option we have explored so far. 

# Using the equipment
If you are generating no more than about a brain a month or rarely have brains then it's probably best to have brains run for you by another person in your lab or by the Facility. Users expecting to regularly generate at least about 3 to 4 brains a month can be trained to run them independently on the serial section microscopes. **Regardless of who runs your brains, you should have an intro session on the equipment and analysis approaches.** There may be a long queue for training, so enquire well in advance. Of course feel free to shadow trained users from your lab, but will still need to be formally trained before using the equipment. 



Initial training on the serial section systems takes about 10 hours: typically there are 5 training sessions spread across 3 or 4 days. These are booked in a block in advance to ensure they take place in close succession. Each session takes about 90 minutes plus another hour or two  to discuss data handling and pre-processing (compressing data, transferring to server, registering, etc). You will need a minimum of 5 brains for initial training but we can get through up to about a dozen or so if you have them. After these initial sessions you will book the equipment yourself and run samples under supervision until you feel confident to run independently. The training process is time consuming because imaging is obviously a destructive process so you only get one chance to correctly set up the sample.

## How to sign up
Contact Rob via SWC Slack and provide the following information:
 * Which lab are you in?
 * What is your role and who are you working with?
 * If you are here as intern, masters student, or similar how long are you staying?
 * How many brains do you expect to serial section every month?
 * Describe briefly what are the main things you want to image and quantify. e.g. count cells with rabies tracing, or map electrode tracks. 
 * If you've not done so already, start an account on the [PPMS booking system](https://swc-advanced-microscopy.github.io/facility_webpage/faq/).
 * Your brains must be *well perfused* and *undamaged*, or they will not register well to the atlas.  See below.
 * Review the acquisition software [user guide](https://bakingtray.mouse.vision/users/user_guide) before your first training session.
 * If you are unfamiliar with the Linux command line, please [read this guide](https://stitchit.mouse.vision/further-reading/useful-linux-commands) and try to get a little experience before training. You will need to use the command line to post-process your data. 
 * Once trained, book sessions via [PPMS](https://ppms.eu/ucl-swc/?Imaging). Expect that you will need about about 10 to 12 hours per brain for cell counting and about 6 to 8 hours for bulk projections or electrode tracks.

# Preparing brain samples for imaging
A major advantage of serial sectioning is that it generates a seamless 3D data set that can be registered to a standard atlas.
For this whole process to work well the sample should be well perfused (no blood) and be undamaged. 
Badly perfused samples can cut poorly, producing artefacts. 
Damaged brains tend to register badly to the atlas. 


## General sample prep
* Perfuse as normal in 4% PFA. Do not drop-fix.
* Take **great care** removing the brain from the skull. Aim for zero damage. Use a dissection scope if it helps. Keep at least some of the olfactory bulbs and the cerebellum. These are necessary for the mounting process.
* If you see dura adhering to the surface, remove it with care. 
* Post-fix overnight in 4% PFA at 4 degrees C. This is more important for rat brains: these may need two days. 
* Store in regular PBS or 50 mM PB at 4 degrees C for at least 12 hours before imaging. There is usually PB down in the AMF prep area in 2L bottles. Avoid going straight from PFA to 50 mM PB then imaging the same day: these brains tend to swell whilst they are being imaged. (Sucrose is not involved: we aren't using a cryostat.)  
* Longer term storage (months) is not encouraged because brains deform over time. If necessary, however, use 0.01% azide **and label as such**. Do not use higher azide concentration: that stuff is really dangerous. **Thoroughly wash all samples stored in azide before bringing them down for sectioning**. 

## Rat perfusion tips
For producing rat brains with all blood removed try the following:

1. Use pentobarbital for overdose if you are not using it already, and use enough to knock it out in around 30s. About 2-3 ml per animal.
2. Time between pento injection and starting perfusion should be as low as possible (under a minute). You will need a fast and precise dissection. 
3. Perfuse with about 150 ml of PBS or PB over 2-3 minutes followed by 200 ml of PFA for 4-5 minutes. The idea is to have enough flow at a good enough speed.

The basic cause of blood is more time spent after Pento injection and before start of perfusate flow leads to internal blood clotting (more viscous with time), and becomes difficult to push out especially in the finer vessels and capillaries.



# How to cite the equipment
The serial section equipment in the facility are not yet associated with a methods paper. You can cite using DOIs for the software repositories:

* **BakingTray acquisition software**: [GitHub link](https://github.com/SWC-Advanced-Microscopy/BakingTray), [DOI](https://zenodo.org/badge/latestdoi/96208671)
* **StitchIt image assembly**: [GitHub link](https://github.com/SWC-Advanced-Microscopy/StitchIt), [DOI](https://zenodo.org/badge/latestdoi/57851444)

A reasonable way to write the methods would be:

"We imaged the brains using serial section ([Mayerich 2008](https://doi.org/10.1111/j.1365-2818.2008.02024.x)) two-photon ([Ragan 2012](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3297424/)) microscopy. Our microscope was controlled by ScanImage Basic (MBF Bioscience) using BakingTray, a custom software wrapper for setting up the imaging parameters ([DOI](https://zenodo.org/badge/latestdoi/96208671)). Images were assembled using StitchIt ([DOI](https://zenodo.org/badge/latestdoi/57851444))"