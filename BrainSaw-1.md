# BrainSaw 1

## Specs
* Excitation: MaiTai eHP DS (usable range ~750 to 1040 nm)
* Laser modulation: Conoptics Pockel's cell
* Detection: Four PMT channels. [Hamamatsu R10699 multialkali](https://www.hamamatsu.com/resources/pdf/etd/R10699_TPMS1074E.pdf). 
* Objective: Nikon 16x NA 0.8 water immersion
* Scanhead: 8 kHz resonant scanner optically coupled to galvo


## Filters
### Dichroic pass bands 
* [FF635-Di01](https://www.idex-hs.com/store/product-detail/ff635_di01_25x36/fl-006868): long pass splits red from far red.
* [DMSP-490R](https://www.thorlabs.com/thorproduct.cfm?partnumber=DMSP490R): short pass to split green from blue.


### Bandpass filters
| Chan #  | "Color"  | Dichroic range (nominal) | Band-pass filter |
| ---- | ---- | ---- | ---- |
|1 | Far red | ~700 – 635 nm ([Brightline 676/29](https://ahf.de/en/products/spectral-analysis-photonic/optical-filters/individual-filters/bandpass-filters/600-699-nm/676-29-brightline-hc/F39-676)) | 700-661 nm |
|2 | Red | 635 – 565 nm ([Chroma 605/70m](https://www.chroma.com/products/parts/et605-70m)) | 640 – 570 nm (21/02/2019) |
|3 | Green | 565 – 495 nm ([Brightline 525/39](https://www.idex-hs.com/store/product-detail/ff01_525_39_25/fl-004547)) | 550 – 505 nm (30/01/2019) |
|4 | Blue | <495 nm  ([Brightline basic 460/60](https://ahf.de/produkte/spektralanalytik-photonik/optische-filter/einzelfilter/bandpass-filter/400-499-nm/460-60-brightline-hc/F39-461)) | 491 – 437 nm (07/02/2019) |

![brainsaw_filters](https://github.com/SWC-Advanced-Microscopy/facility_webpage/assets/5427811/9d889adb-3697-4b7a-8d53-e5465d89c934)


