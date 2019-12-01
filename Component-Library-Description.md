# EBeam Component Library Descriptions

This page includes a summary of each component included in the EBeam libraries. For additional information for each component, refer to the [Documentation Folder](https://github.com/lukasc-ubc/SiEPIC_EBeam_PDK/tree/master/Documentation).

**Contents**
* [Components with Models](#components-with-models)
* [Components in Development](#components-in-development)
* [Components in SiEPIC_UW_EBeam_PDK](#components-in-siepic-uw-ebeam-pdk)

**Documentation Templates**
* [[Template] Components with Models](#template-components-with-models-1)
* [[Template] Other Components](#template-other-components-1)

# Components with Models
All the components included in this section have compact models, are embedded into the SiEPIC_EBeam_PDK in KLayout under the **EBeam - Components with models** Library, and have Lumerical Interconnect compact models for simulation.

* [Adiabatic Coupler](#Adiabatic-Coupler)
* [Bragg Gratings](#Bragg-Gratings)
* [Broadband Directional Coupler](#Broadband-Directional-Coupler)
* [Crossing](#Crossing)
* [Directional Coupler](#Directional-Coupler)
* [Disconnected Waveguide](#Disconnected-Waveguide)
* [Fibre Grating Coupler](#Fibre-Grating-Coupler)
* [Ring Resonator](#Ring-Resonator)
* [Taper](#Taper)
* [Terminator](#Terminator)
* [Waveguide](#Waveguide)
* [Y-Branch](#Y-Branch)

## Adiabatic Coupler
50/50% 2×2 broadband adiabatic 3-dB couplers/splitters. Two 3-dB couplers can be used to make an unbalanced Mach-Zehnder Interferometer (MZI), showing a large extinction ratio. The advantage of this device compared to the Y-Branch is that it has 2x2 ports, thus the MZI has two outputs. Compared to the directional coupler, it is less wavelength sensitive.

**Compact Model Information**
* Model Name: **Ebeam_adiabatic_te1550 & ebeam_adiabatic_tm1550**
* Support for **TE and TM** polarization using their respective models
* Operating at 1550 nm wavelength
* Performance
  * Insertion Loss: **TBD**
  * 3dB Bandwidth:**TBD**
* List of Parameters
  * N/A
* For use with strip waveguides only
* Splitting ratio was extracted from the unbalanced MZI spectra.
* Excess loss negligible

Reference:
* Han Yun, et al., "2×2 Adiabatic 3-dB Coupler on Silicon-on-Insulator Rib Waveguides", Proc. SPIE, Photonics North 2013, vol. 8915, pp. 89150V, 06/2013 [http://dx.doi.org/10.1117/12.2037968](http://dx.doi.org/10.1117/12.2037968) 

## Bragg Gratings
Uniform waveguide Bragg gratings, 1st order, TE polarization. This design provides a simple method of varying the grating strength (kappa) by changing the corrugation width (0 to 150 nm) and/or grating misalignment. The gratings can be either rectangular or sinusoidal (sinusoidal have more predictable performance).

**Compact Model Information**
* Model Name: **ebeam_bragg_te1550**
* Support for **TE** polarization
* Operating at 1550 nm wavelength
* Performance
  * Insertion Loss: **TBD**
  * 3dB Bandwidth:**TBD**
* List of Parameters
  * Number of Grating Periods (default: 300)
  * Grating Period (microns) (default: 0.317)
  * Corrugation Width(microns) (default: 0.05)
  * Grating Misalignment (microns) (default: 0)
  * Grating Type (False = Rectangular, True = Sinusoidal) (default: False)
  * Waveguide Width (microns) (default: 0.5)
* Grating misalignment:
  * Kappa ranging from ~0 to 140,000 m-1, for a fixed ∆W = 50 nm, with misalignment technique
  * Measured with oxide cladding

Reference:
* Xu Wang, et al., "Precise control of the coupling coefficient through destructive interference in silicon waveguide Bragg gratings", Optics Letters, vol. 39, issue 19, pp. 5519-5522, 10/2014 [http://dx.doi.org/10.1364/OL.39.005519](http://dx.doi.org/10.1364/OL.39.005519)

## Broadband Directional Coupler
50/50% broadband directional 3-dB couplers. Two 3-dB couplers can be used to make an unbalanced Mach-Zehnder Interferometer (MZI), showing a large extinction ratio. The advantage of this device compared to the Y-Branch is that it has 2x2 ports, thus the MZI has two outputs. Compared to the directional coupler, it is less wavelength sensitive.

**Compact Model Information**
* Model Name: **ebeam_bdc_te1550**
* Support for **TE** polarization
* Operating at 1550 nm wavelength
* Performance
  * Insertion Loss: **TBD**
  * 3dB Bandwidth:**TBD**
* List of Parameters
  * N/A
* Splitting ratio was extracted from the unbalanced MZI spectra.
* Excess loss negligible


Reference:
* Zeqin Lu, Han Yun, Yun Wang, Zhitian Chen, Fan Zhang, Nicolas A. F. Jaeger, Lukas Chrostowski, "Broadband silicon photonic directional coupler using asymmetric-waveguide based phase control", Opt. Express, vol. 23, issue 3: OSA, pp. 3795--3808, 02/2015, [http://www.opticsexpress.org/abstract.cfm?URI=oe-23-3-3795](http://www.opticsexpress.org/abstract.cfm?URI=oe-23-3-3795)
 
## Crossing
Crossings are used to support the routing of more complex photonic circuits. Improvement to the waveguide’s transmission can be achieved by reducing diffraction that occurs in the component’s centre crossing region. To widen the waveguide’s core, elliptical mode expanders are used for this component.

**Compact Model Information**
* Model Name: **ebeam_crossing4**
* Support for **TE and TM** polarization using their respective models
* Operating at 1550 nm wavelength
* Performance
  * Transmission Loss: < 0.2 dB
  * Crosstalk and reflection: < 40 dB in a broad bandwidth of 20 nm
* List of Parameters
  * N/A
  
Reference:
* P. Sanchis, et al., Highly efficient crossing structure for silicon-on-insulator waveguides, Opt. Lett., vol. 34, no. 18, pp. 2760-2762, 2009.
* Yi Zhang, Shuyu Yang, Andy Eu-Jin Lim, Guo-Qiang Lo, Christophe Galland, Tom Baehr-Jones, and Michael Hochberg, "A compact and low loss Y-junction for submicron silicon waveguide," Opt. Express 21, 1310-1316 (2013)

## Directional Coupler
The directional coupler is commonly used for splitting and combining light in photonics. It consists of two parallel waveguides where the coupling coefficient is influenced by the waveguide length and the distance between waveguides. 

**Compact Model Information**
* Model Name: **ebeam_dc_te1550**
* Support for **TE** polarization
* Operating at 1550 nm wavelength
* Performance
  * Insertion Loss: **TBD**
  * 3dB Bandwidth:**TBD**
* List of Parameters
  * Coupler Length (default: 10)

Reference:
* **TBD**

## Disconnected Waveguide
This component is a non-physical component that represents a broken or unterminated waveguide when simulated in Lumerical Interconnect. This component models what happens for a blunt waveguide ending (500 x 220 nm). Such a disconnect is identified as an error during layout verification, however, this effect is included in the Library for completeness to understand what happens when a port is left disconnected. 
This model is automatically used to simulate what happens when a component's pins are not terminated (see Terminator) or otherwise connected. INTERCONNECT assumes that there is no reflection from disconnected ports; the assumption is that there is a perfect matching between the component and whatever is outside (perfectly absorbing). This isn't physically correct. To account for the reflections from disconnected ports, the SiEPIC PDK in KLayout automatically adds this component to every disconnected port found in the layout.

**Compact Model Information**
* Model Name: **ebeam_disconnected_te1550 & ebeam_disconnected_tm1550**
* Support for TE and TM polarization using their respective models
* Operating at 1550 nm  wavelength
* One port

## Fibre Grating Coupler
Fully-etched fibre-waveguide grating couplers with sub-wavelength gratings showing high coupling efficiency as well as low back reflections for both transverse electric (TE) and transverse magnetic (TM) modes. EBeam fabrication cost is reduced by ~2-3X when eliminating the shallow etch.

**Compact Model Information**
* Model Name: **ebeam_gc_te1550 & ebeam_gc_tm1550**
* Support for **TE and TM** polarization using their respective models
* Operating at **TBD** nm wavelength
* Performance
  * TE – 4.1 dB loss, 30.6 nm 1-dB bandwidth
  * TM – 3.7 dB loss, 47.5 nm 1-dB bandwidth
* List of Parameters
  * N/A

Reference:
* Yun Wang, et al., "Focusing sub-wavelength grating couplers with low back reflections for rapid prototyping of silicon photonic circuits", Optics Express, vol. 22, no. 17: OSA, pp. 20652-20662, 08/2014, http://dx.doi.org/10.1364/OE.22.020652 
* Yun Wang, et al., “Apodized focusing fully etched sub-wavelength grating couplers”, Photonics Journal, 2015
* Yun Wang, et al., “Design of Broadband Sub-Wavelength Grating Couplers with Low Back Reflection”, Optics Letters, 2015
* Yun Wang, et al., “Compact single-etched sub-wavelength grating couplers for O-band application”, Optics Express, 2017


## Ring Resonator
Useful for filters, sensors, etc. and to extract fabrication non-uniformity.

**Compact Model Information**
* Model Name: **ebeam_dc_halfring_straight**
* Support for **TE and TM** polarization using the respective orthogonal identifier parameter
* Performance
  * Found that for EBeam process with existing wafer stock, the wavelength variation for resonators across the chip was +/- 3 nm. Grating coupler insertion loss varied by +/- 1.5 dB.
  * Un-optimized ring: Line-width = 40 pm; Extinction Ratio = 6 dB
* List of Parameters
  * Radius (microns) (default: 10)
  * Waveguide Width (microns) (default: 0.5)
  * Gap (microns) (default: 0.2)
  * Coupler Length (microns) (default: 0)
  * Orthogonal Identifier ((default: 1 where 1 = TE, 2 = TM)

Reference:
* L. Chrostowski, et al., "Impact of Fabrication Non-Uniformity on Chip-Scale Silicon Photonic Integrated Circuits", Optical Fiber Conference, 2014 http://dx.doi.org/10.1364/OFC.2014.Th2A.37

## Taper
Tapers are used to connect devices with different waveguide widths to prevent loss and ensure a smaller area for waveguide transitions. The taper length is dependent on the indicated waveguide widths.

**Compact Model Information**
* Model Name: **ebeam_taper_te1550**
* Support for **TE** polarization
* Operating at 1550 nm wavelength
* Performance
  * Insertion Loss: **TBD**
  * 3dB Bandwidth:**TBD**
* List of Parameters
  * Waveguide Width1 (default: 0.5 - Note: only values of 0.4, 0.5, 0.6 are supported)
  * Waveguide Width2 (default: 3 - Note: only values of 1, 2, 3 are supported)
  * Waveguide Width3 (default: 10 - Note: only values in the range of 1-10 are supported)

Reference:
* **TBD**

## Terminator
This component is used to terminate a waveguide. This terminator is a nano-taper that spreads the light into the oxide and is used for efficient edge coupling. Even if a waveguide crosses near this taper end, the reflection is minimal. This is included in this model, 1 µm away, therefore, the model is a worst-case reflection. To terminate unused ports on components to avoid reflections, refer to Disconnected Waveguides. 

**Compact Model Information**
* Model Name: **ebeam_terminator_te1550 & ebeam_terminator_tm1550**
* Support for **TE and TM** polarization using their respective models
* Operating at 1550 nm wavelength
* Performance
  * Insertion Loss: **TBD**
  * 3dB Bandwidth:**TBD**
* List of Parameters
  * **Parameter (default: TBD)**

Reference:
* **TBD**

## Waveguide
Waveguides are components that guide waves. Although these are individual components that can be adjusted for use, it is recommended to draw paths in KLayout and convert them to waveguides using the built-in SiEPIC features. 

Waveguide_bump is specifically used to make a slightly longer waveguide within the same amount of space, e.g., 20 µm, plus 50 nm.

**Compact Model Information**
* Model Names: **Waveguide, Waveguide_Bend, Waveguide_SBend, Waveguide_Straight, Waveguide_bump**
* Support for **TE and TM** polarization
* Operating around 1550 nm wavelength
* Performance (September 2019 from [https://www.appliednt.com/nanosoi/](https://www.appliednt.com/nanosoi/))
  * TE: Straight Waveguide Loss of 1.5 dB/cm, Curved Waveguide Loss of 3.8 dB/cm
  * TM: Straight Waveguide Loss of 2.4 dB/cm, Curved Waveguide Loss of 3.0 dB/cm
* Waveguide Width ranging from 0.4 µm to 3.5 µm
* SiEPIC & UBC researchers typically use 500 nm for TE and TM
* Waveguide Height ranging from 210 to 230 nm
* Drawn in KLayout using Waveguide Type = ROUND_PATH

List of Parameters
* For model: Waveguide 
  * Radius (microns) (default: 5)
  * Width (microns) (default: 0.5)
  * Adiabatic (default: No)
  * Bezier Parameter (default: 0.35)
  * Layers (default: Waveguide)
  * Widths (microns) (default: 0.5)
  * Offsets (microns) (default: 0)
* For model: Waveguide_Bend
  * Radius (microns) (default: 10)
  * Waveguide Width (microns) (default: 0.5)
* For model: Waveguide_SBend
  * Waveguide Length (microns) (default: 10)
  * Waveguide Offset Height (microns) (default: 2)
  * Waveguide Width (microns) (default: 0.5)
  * Waveguide Bend Radius (microns) (default: 5)
* For model: Waveguide_Straight
  * Waveguide Length (nm) (default: 10000)
  * Waveguide Width (nm) (default: 500)
* For model: Waveguide_bump
  * Regular Waveguide Length (microns) (default: 10)
  * Waveguide Angle (degrees) (default: 5)
  * Waveguide Width (microns) (default: 0.5)

Reference:
* R. J. Bojko, J. Li, L. He, T. Baehr-Jones, M. Hochberg, Y. Aida, "Electron beam lithography writing strategies for low loss high confinement silicon optical waveguides", J. Vac. Sci. Technol. B, vol. 29, no. 6, Oct. 2011.
* Performance Results: https://www.appliednt.com/nanosoi/ 


## Y-Branch
50/50% 3dB splitter. Useful for splitting light, Mach-Zehner Interferometers, etc. The layout parameters for the device were taken from the journal paper below, and implemented in EBeam lithography.

**Compact Model Information**
* Model Name: **ebeam_y_1550**
* Support for **TE** polarization
* Operating at **1550** nm wavelength
* Performance
  * Excess Loss: < 1 dB
  * Insertion Loss: 0.28 dB
  * 3dB Bandwidth:**TBD**
* List of Parameters
  * N/A

Reference:
* Y Zhang, et al., “A compact and low loss Y-junction for submicron silicon waveguide”, Opt. Express, 21/1, pp. 1310-1316 (2013) http://dx.doi.org/10.1364/OE.21.001310

# Components in Development
All the components included in this section are likely missing compact models, are embedded into the SiEPIC_EBeam_PDK in KLayout under the **EBeam - dev** Library, and have not yet been simulated.

* Apodized Bragg Grating
* Bent_Coupled_Half_Ring
* Bezier_Bend
* Cavity Hole
* Contra-Directional Coupler
* Contra-Directional Coupler (Sub-wavelength - clad modulated)
* Contra-Directional Coupler (Sub-wavelength)
* Contra-Directional Coupler (coupler apodized)
* Contra-Directional Coupler (period chirped)
* DirectionalCoupler_SeriesRings
* DoubleBus_Ring
* Focusing Sub-wavelength grating coupler (fswgc)
* IRPH_MRR
* MMI_2x2
* PhC H0 cavity with waveguide
* PhC H0 cavity with waveguide, no etching
* PhC H0 cavity with waveguide, with hexagon cell
* PhC L3 cavity with waveguide
* PhC W1 Waveguide
* SEM_example
* SWG Fibre Grating Coupler
* SWG_Multibox_ring
* SWG_ring
* SWG_to_strip_waveguide
* SWG_waveguide
* Spiral
* SpiralWaveguide
* Spiral_BraggGrating
* Spiral_BraggGrating_Slab
* Spiral_CDC_BraggGrating
* Spiral_NoCenterBraggGrating
* Tapered Ring
* TestStruct_DoubleBus_Ring
* TestStruct_DoubleBus_Ring2
* Universal Grating Coupler
* Waveguide_Arc
* ebeam_BondPad
* Ebeam_bdc_tm1550
* Ebeam_dc
* Ebeam_dc_halfring_arc
* Ebeam_gc_te1310
* Ebeam_gc_te1310_broadband
* ebeam_gc_te1550_90nmSlab
* Ebeam_gc_te1550_broadband
* Ebeam_splitter_adiabatic_1x2
* Ebeam_splitter_adiabatic_swg_assist_te1550
* Ebeam_splitter_adiabatic_swg_te1550
* Ebeam_swg_edgecoupler
* strip_to_slot


# Components in SiEPIC_UW_EBeam_PDK
All the components included in this section are included in the [SiEPIC_UW_EBeam_PDK in the Dropbox](https://www.dropbox.com/sh/1z4h72a4ngotvx6/AACsg9EHvPbl5Nyto63MPEmda?dl=0).

* [Adiabatic Coupler](#uw-pdk-Adiabatic-Coupler)
* [Bragg Gratings](#uw-pdk-Bragg-Gratings)
* [Broadband Directional Coupler](#uw-pdk-Broadband-Directional-Coupler)
* [Grating-Assisted Contra-Directional Coupler](#uw-pdk-Grating-Assisted-Contra-Directional-Coupler)
* [Crossing](#uw-pdk-Crossing)
* [Fibre Grating Couplers](#uw-pdk-Fibre-Grating-Couplers)
* [Mode Division Multiplexing](#uw-pdk-Mode-Division-Multiplexing)
* [Ring Resonator](#uw-pdk-Ring-Resonator)
* [Adiabatic Ring Resonator](#uw-pdk-Adiabatic-Ring-Resonator)
* [Shot Pitch](#uw-pdk-Shot-Pitch)
* [Sub-Wavelength Gratings](#uw-pdk-Sub-Wavelength-Gratings)
* [Terminator](#uw-pdk-Terminator)
* [Waveguide](#uw-pdk-Waveguide)
* [Y-Branch](#uw-pdk-Y-Branch)


## [UW_PDK] Adiabatic Coupler
Refer to [Dropbox](https://www.dropbox.com/sh/1z4h72a4ngotvx6/AACsg9EHvPbl5Nyto63MPEmda?dl=0) Folder: Adiabatic_3dB_Coupler

## [UW_PDK] Bragg Gratings
Refer to [Dropbox](https://www.dropbox.com/sh/1z4h72a4ngotvx6/AACsg9EHvPbl5Nyto63MPEmda?dl=0) Folder: Bragg

## [UW_PDK] Broadband Directional Coupler
Refer to [Dropbox](https://www.dropbox.com/sh/1z4h72a4ngotvx6/AACsg9EHvPbl5Nyto63MPEmda?dl=0) Folder: Broadband_DC

## [UW_PDK] Grating-Assisted Contra-Directional Coupler
Refer to [Dropbox](https://www.dropbox.com/sh/1z4h72a4ngotvx6/AACsg9EHvPbl5Nyto63MPEmda?dl=0) Folder: ContraDC

Uniform and apodized add-drop filters without an FSR, using Bragg-grating assisted contra-directional couplers. (De-)Multiplexers can be implemented by cascading multiple of such devices.

Performance: 
* Bandwidth ranging from sub-nanometer to 10+ nm depending on the coupler gap and grating design
* Sidelobe suppression: 10 to 20 dB using Gaussian apodization
* 4-channel CWDM (de-)multiplexer: flat-top responses, 1-dB bandwidth of 8 to 12 nm, crosstalk of -20 dB (Ref: CLEO 2013)

Design tools & methodology: 
* Eigenmode (Lumerical MODE Solutions)
* Scripted mask layout (Mentor Graphics Pyxis)
* Number of fabrication iterations (separate runs) to get to published results: 3
* Number of variations fabricated: 4

Reference: 
* W. Shi, el al., "Silicon CWDM Demultiplexers Using Contra-Directional Couplers," in CLEO: 2013, Optical Society of America, paper CTu3F.5. http://dx.doi.org/10.1364/CLEO_SI.2013.CTu3F.5
* W. Shi, et al., "Ultra-compact, flat-top demultiplexer using anti-reflection contra-directional couplers for CWDM networks on silicon," Opt. Express  21, 6733-6738 (2013).http://dx.doi.org/10.1364/OE.21.006733
* W. Shi, et al., “Silicon photonic grating-assisted, contra-directional couplers” Optics Express, Vol 21, No 6, p. 6733, 2013, http://dx.doi.org/10.1364/OE.21.003633

## [UW_PDK] Crossing
Refer to [Dropbox](https://www.dropbox.com/sh/1z4h72a4ngotvx6/AACsg9EHvPbl5Nyto63MPEmda?dl=0) Folder: Crossing

## [UW_PDK] Fibre Grating Couplers
Refer to [Dropbox](https://www.dropbox.com/sh/1z4h72a4ngotvx6/AACsg9EHvPbl5Nyto63MPEmda?dl=0) Folder: FibreGratingCouplers

## [UW_PDK] Mode Division Multiplexing (MDM)
Refer to [Dropbox](https://www.dropbox.com/sh/1z4h72a4ngotvx6/AACsg9EHvPbl5Nyto63MPEmda?dl=0) Folder: Mode_Division_Mux

### MDM: Multimode Ring Resonator Filters
We designed and fabricated a two-mode SOI ring resonator for MDM systems. By optimizing the device parameters, we have ensured that each mode is treated equally within the ring. Using adiabatic Bezier curves in the ring bends, our ring demonstrated a signal-to-crosstalk ratio above 18 dB for both modes at the through and drop ports. We conclude that the ring resonator has the potential for filtering and switching for MDM systems on SOI.

Performance:<br><figure>
  <img src="https://i.imgsafe.org/73862c6.png" alt="2" width = "400"  ><br>
</figure>
Design tools & methodology:
* 3D FDTD (Lumerical Solutions) 
* 3D EME (FIMMWAVE) 
* Scripted mask layout (Mentor Graphics Pyxis)
* Number of fabrication iterations (separate runs) to get to published results: 1
* Number of variations fabricated: 60

Reference: 
* Bryce A. Dorin and Winnie N. Ye, "Two-mode division multiplexing in a silicon-on-insulator ring resonator," Opt. Express 22, 4547-4558 (2014)
http://dx.doi.org/10.1364/OE.22.004547


### MDM: Photonic Crystal Slot-Microcavity
We report the fabrication and characterization of a silicon-based photonic integrated circuit consisting of a photonic crystal slot-cavity, waveguides, and grating couplers, designed as a robust, easy-to-use device for enhancing light-matter interactions at a precise location inside a fluidic medium, while minimizing fabrication complexity. Measured Q values in excess of 7500 for circuits immersed in hexane and operating near 1.5 μm are obtained, in good agreement with simulations. The detection limit for changes in solvent refractive index unit (RIU) for these structures, which have not been optimized, is 2.3×10−5 RIU.

  <img src="https://i.imgsafe.org/12a0df0.png" alt="1" width ="300"><br>

Design tools & methodology: 
* 3D-FDTD (Lumerical FDTD Solutions)
* Scripted mask layout (Mentor Graphics Pyxis)

Reference: 
* S. H. Mirsadeghi, et al., “Photonic crystal slot-microcavity circuit implemented in silicon-on-insulator: High Q operation in solvent without undercutting”, APL 102, 131115 (2013)
http://dx.doi.org/10.1063/1.4799963


## [UW_PDK] Ring Resonator
Refer to [Dropbox](https://www.dropbox.com/sh/1z4h72a4ngotvx6/AACsg9EHvPbl5Nyto63MPEmda?dl=0) Folder: Ring

Useful for filters, sensors, etc.  Also useful to extract fabrication non-uniformity

Performance: 
* Found that for EBeam process with existing wafer stock, the wavelength variation for resonators across the chip was +/- 3 nm.  Grating coupler insertion loss varied by +/- 1.5 dB.
* Un-optimized ring: Line-width = 40 pm; Extinction Ratio = 6 dB
* <img src="https://i.imgsafe.org/260760d.png" width = "300">

Design tools & methodology:
* Eigenmode (Lumerical MODE Solutions)
* Scripted mask layout (Mentor Graphics Pyxis)

Reference: 
* L. Chrostowski, et al., "Impact of Fabrication Non-Uniformity on Chip-Scale Silicon Photonic Integrated Circuits", Optical Fiber Conference, 2014 [http://dx.doi.org/10.1364/OFC.2014.Th2A.37](http://dx.doi.org/10.1364/OFC.2014.Th2A.37)

  
## [UW_PDK] Adiabatic Ring Resonator
Refer to [Dropbox](https://www.dropbox.com/sh/1z4h72a4ngotvx6/AACsg9EHvPbl5Nyto63MPEmda?dl=0) Folder: Ring2

Ring resonator with reduced sensitive to fabrication variations.
* Performance: 2.5X reduction in width sensitivity of resonance wavelength shift.
* Design tools & methodology: Eigenmode (Lumerical MODE Solutions)

Reference: 
* Jared C. Mikkelsen, et al., “Improving the dimensional tolerance of microrings with adiabatically widened bends” [http://dx.doi.org/10.1364/CLEO_SI.2013.CM1F.5](http://dx.doi.org/10.1364/CLEO_SI.2013.CM1F.5)

## [UW_PDK] Shot Pitch
Refer to [Dropbox](https://www.dropbox.com/sh/1z4h72a4ngotvx6/AACsg9EHvPbl5Nyto63MPEmda?dl=0) Folder: ShotPitch

## [UW_PDK] Sub-Wavelength Gratings (SWG)
Refer to [Dropbox](https://www.dropbox.com/sh/1z4h72a4ngotvx6/AACsg9EHvPbl5Nyto63MPEmda?dl=0) Folder: SWG

### SWG: Bends
Waveguide core is based on fully etched silicon blocks, repeated periodically, no upper cladding. Possibility of tailoring waveguide refractive index and optical properties by changing sub-wavelength gratings’ parameters.

Performance: 
* Bend loss (for 90º bend, TE polarization) is in the range 0.8-1.6 dB

Design tools & Methodology:
* MODE (Lumerical) + equivalent refractive index method
* 3D-FDTD (Lumerical FDTD Solutions)
* Scripted mask layout (Pyxis)
* Number of fabrication iterations (separate runs) to get to published results: 2-3
* Number of variations fabricated: ~50

Reference:  
* Valentina Donzella et al. “Sub-wavelength grating components for integrated optics applications on SOI chips,” Optics Express, 22(17), 21037-21050 (2014) http://dx.doi.org/10.1364/OE.22.021037

### SWG: Directional Coupler
Waveguide core is based on fully etched silicon blocks, repeated periodically, no upper cladding.
The SWG-based directional coupler has lower sensitivity to changes of central wavelength and to fabrication errors; furthermore, it introduces improvements in terms of wavelength flatness.

Performance: 
* Flat wavelength response on a wavelength span of more than 40 nm (TE and TM modes).
Design tools & Methodology:
* MODE (Lumerical) + equivalent refractive index method
* 3D-FDTD (Lumerical FDTD Solutions)
* Scripted mask layout (Pyxis)
* Number of fabrication iterations (separate runs) to get to published results: 2
* Number of variations fabricated: ~100

Reference: 
* V. Donzella et al. “Compact and broad band directional coupler for sub-wavelength grating SOI components”, IEEE Photonics Conference (IPC), 2014, ThF1.3

### SWG: SWG-to-strip waveguide taper
Converter to/from SWG-based waveguides and strip waveguides (TE and TM polarized light). Measurements have been performed with no upper cladding.

Performance: 
* Taper Loss in the range 0.4-0.8 dB
* Taper length is 30 um
<td> <figure>
  <img src="https://i.imgsafe.org/2747166.png" alt="1" width ="300"  ><br>
</figure></td>

Design tools & Methodology: 
* MODE (Lumerical) + equivalent refractive index method
* 3D-FDTD (Lumerical FDTD Solutions)
* Scripted mask layout (Pyxis)
* Number of fabrication iterations (separate runs) to get to published results: 2
* Number of variations fabricated: ~20

Reference: 
* Valentina Donzella et al. “Sub-wavelength grating components for integrated optics applications on SOI chips,” Optics Express, 22(17), 21037-21050 (2014) http://dx.doi.org/10.1364/OE.22.021037


### SWG: Ring Resonator
SWG-based point coupled ring resonator.

Performance: Q factor in the range of 1,000 to 6,000

Design tools & methodology:
* MODE (Lumerical) + equivalent refractive index method
* 3D-FDTD (Lumerical FDTD Solutions)
* Scripted mask layout (Pyxis)
* Number of fabrication iterations (separate runs) to get to published results: 2
* Number of variations fabricated: ~100

Reference: 
* Valentina Donzella et al., “Design and fabrication of SOI micro-ring resonators based on sub-wavelength grating waveguides”

## [UW_PDK] Terminator
Refer to [Dropbox](https://www.dropbox.com/sh/1z4h72a4ngotvx6/AACsg9EHvPbl5Nyto63MPEmda?dl=0) Folder: Terminator
	
## [UW_PDK] Waveguide
Refer to [Dropbox](https://www.dropbox.com/sh/1z4h72a4ngotvx6/AACsg9EHvPbl5Nyto63MPEmda?dl=0) Folder: Waveguides

## [UW_PDK] Y-Branch
Refer to [Dropbox](https://www.dropbox.com/sh/1z4h72a4ngotvx6/AACsg9EHvPbl5Nyto63MPEmda?dl=0) Folder: Ybranch

# [Template] Components with Models
**[Insert Description]**

**Compact Model Information**
* Model Name: **[Insert Model Name]**
* Support for **[TE, TM, or TE and TM]** polarization
* Operating at **TBD** nm wavelength
* Performance
  * Insertion Loss: **TBD**
  * 3dB Bandwidth:**TBD**
* List of Parameters
  * **Parameter (default: TBD)**

Reference:
* **TBD**