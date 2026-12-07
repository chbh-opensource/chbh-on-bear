# MEG at CHBH

Guides and documentation for MEG analysis and data collection at the CHBH


<div class="grid cards" markdown>

-   **Technical Information**

    ---

    Essential hardware and infrastructure details

    - [The MEG](hardware/meg.md)
    - [MEG Safety](hardware/safety.md)
		- [MEG Contraindications](hardware/contraindications.md)
	- How to [Open the MSR](hardware/msr.md)
		- MSR [Dimensions](hardware/dimensions.md)
	- [Helium Recycling System](hardware/ihr.md) (the IHR)
	- [LabJack](hardware/meg-labjack.md)
	- [SIGGI II Impedance Meter](pdfs/SIGGI_II_User_Manual.pdf)
	- [EyeLink 1000 Plus Operations Guide](acquisition/eyelink_operations_guide.md)
		- [Copying EyeLink EDF Files](acquisition/copying_edf_files.md)
		- [EyeLink Demo Code](acquisition/eyelink_demo.md)
	- [Charging EyeLink batteries](acquisition/charging_eyelink_batteries.md)
	- [EyeLink Settings](acquisition/eyelink_settings.md)
	- [EyeLink Analog Output](acquisition/eyelink_analog_output.md)
	- VPixx [X-Rite i1Display Pro](hardware/x_rite_i1_display_pro.md)
	- MRI T1 Scan
		- [Parameters](hardware/t1_scan_parameters.md)
	- [NATUS TP-300](hardware/tp_300.md)
	- [VPixx PROPixx](hardware/propixx.md)
	- [VPixx SOUNDPixx](hardware/soundpixx.md)
	- NAtA LxPads
		- [Recovering responses via NAtA Interface](hardware/nataresponse.md)
	- [Digitimer DS7A](hardware/DS7A.md)
	- [L2V Converter](hardware/L2V.md) (*photodiode*)
	- [3D Accelerometer](hardware/3Daccel.md)
	- [MSR Video Capture](hardware/msrvidcap.md)
	- PC Specifications
		- [CHBH-ST-MEG-W02](hardware/megstim.md) Stimulus PC
		- [EyeLink 1000 Host](hardware/eyelinkhost.md)
		- [DACQ Console](hardware/sinuhe.md) "Sinuhe"


-   **Data Acquisition**

    ---
	
	Requesting Lab usage
	
	- [Becoming a MEG Operator](acquisition/becomemegop.md)
	- [MEG Bookings](acquisition/megbookings.md)
		- [Requesting out-of-hours access](https://forms.office.com/Pages/ResponsePage.aspx?id=z8oksN7eQUKhXDyX1VPp8yoGKIcHP8FHh82NAR1nFAJUQ01ISTJHSUQ0U09GUEdTMEs0T0paT0tXMiQlQCN0PWcu)
		- [Weekend Working](acquisition/weekendwork.md)

    Equipment and setup for data collection

    - [MEG Acquisition Checklist](acquisition/meg-acquisition-checklist.md)
		- [Noisy Channels](acquisition/noisy_channels.md)
		- [Fixing Noisy Channels](acquisition/to_fix_noisy_channels.md)
			- [Nosiy Data](acquisition/noisy_data.md)
		- [Perform a "RAP"](acquisition/rap.md)
		- [Restart Acquisition](acquisition/restart_acquisition.md)
		- [Metal items Checklist](pdfs/Metal_items_checklist.pdf)
		- [Atypical MEG Signals](acquisition/atypical_meg_signals.md)
		- [cHPI coil set change dates](acquisition/coilchange.md)
	- [Moving the Gantry](acquisition/moving-the-gantry.md)
	- [Participant Positioning](acquisition/participant_positioning.md)
	- [Correct Positioning & Usage of EEG Caps](acquisition/position_usage_eeg_caps.md)
	- [EEG & MEG](acquisition/eeg_meg.md)
	- [Copying MEG data](acquisition/copying_meg_data.md)
	- [MEG Consumables](acquisition/meg-consumables.md)
	- [Tidying Up](acquisition/tidying_up.md)
		- [Cleaning EEG caps](acquisition/cleaning_eeg_caps.md)
	- [Audio Delay Testing](acquisition/audio_delay_testing.md)
	- [MISC Channels](acquisition/misc_channels.md)

    Example Code - mainly MATLAB/PTB

	- [Audio/Visual Task](acquisition/audio_visual_task.md)
	- [*Presentation* Demo](acquisition/presentation_demo.md)
	- [EyeLink Demo Code](acquisition/eyelink_demo.md)
	- [Parallel Port Initialisation](acquisition/pp_initialisation.md)
	- [Elekta Response Pads & LabJack U3-LV](acquisition/elekta_respad_LJ.md)

	
-	**Lab Safety/Useful Documents**

	---
	
	Procedures to follow in case of an emergency
	
	- [Security Contact Details](labsafety/securitycontact.md)
	
	- [Safety Procedures](labsafety/labsafety.md)
	
	- [Metal Detection](labsafety/metal_detectors.md)
	
	- [Key Safe](labsafety/keysafe.md)
	
	- [CHBH H&S Concern Reporting form (Anonymous)](https://www.chbh.bham.ac.uk/chbh/resources-chbh/centre-for-human-brain-health-health-and-safety-concern-form)
	
	Useful Documents/Manuals
	
	- [Documentation](labsafety/documentation.md)
	
	- [MEG Training Checklist](acquisition/meg-training-checklist.md)
		- [Completing the MEG Operator Checklist correctly](acquisition/checklistfillin.md)

-   **Stimulus Delivery/Response Collection**

    ---

    Software/Hardware and methods for stimulus presentation and data collection
	
	- [Stimulus Hardware Layout](../meg/pdfs/MEG_Stimulus_Hardware_Layout.pdf)
		- Only one Stim currently in use
	
	- [Stimulus Delivery & Triggering](stimulus/stimulus_delivery.md)
		- [Delock Parallel Port Card](stimulus/delock_pp_card.md)
	
	- VPixx [PROPixx](https://vpixx.com/products/propixx/) Projector
	
	- [Ishihara Colour Vision Deficiency Test](stimulus/ishihara.md)
	
	- **Audio**
	
		- VPixx [SOUNDPixx](https://vpixx.com/products/soundpixx/) stereo audio system
		- [NATUS](https://www.natusmedicalstore.com/product/041704000/01t5w00000FVqgrAAD) insert earphone TIP-300 ([Etymotic ER-2](../meg/pdfs/ER-2_Earphones-v1-01-2024.pdf))
	
	- **Eyetracking** - [SR Eyelink 1000 tracker](https://www.sr-research.com/eyelink-1000-plus/)
	
	- **Button Box** - [fMRI Button Pad (2-Hand) System (NATA Technologies)](https://natatech.com/products/complete-response-systems/fmri-button-pad-2-hand-system)
	
	- **Electrical Stimulation** - [DS7A Constant Current Stimulator](https://www.digitimer.com/product/human-neurophysiology/peripheral-stimulators/ds7a-ds7ah-hv-current-stimulator/)


-   **Analysis/Quality Control/Education**

    ---

    Data analysis and data quality control procedures
	
	- [FLUX Pipeline](https://www.neuosc.com/flux)
		- [FT Cheatsheet](pdfs/FieldTrip_cheatsheet.pdf) v2024.01<br /><span style="font-size:medium">(*Many thanks to Jim McKay,<br /> Candoo Systems inc.*)</span>
	
	- [MaxFilter Fine-Calibration Files](analysis/maxfiltercalfiles.md)
	
	- [MNE-Python](analysis/mne.md)
	
	- [Phantom Measurement](analysis/phantom_measurement.md)
	
	- [InHouse Measurement](analysis/inhouse_measurement.md)
	
	- [Prepare Headmodel](analysis/prepare_headmodel.md)

    ---

    Education
	
	- [MSc Research Practical](analysis/msc_prac.md)


-   **Troubleshooting/FAQ**

    ---

    Issues encountered, when occured (if required), usual solutions

    - [MEG Troubleshooting](troubleshooting/troubleshooting.md)
	
	- [FAQ](troubleshooting/faq.md)
	
	**Holiday Cover (HC)** - *to provide Cover for MEG Support when on AL*
	
	- [Procedure to request HC](troubleshooting/procedure_hc.md) - *and what it means for any volunteers*
	- [Remunerations](troubleshooting/remunerations.md)
	- [IHR Key User Information](troubleshooting/ihr_key_user.md) - *default information for HC voulnteers.*<br />
	*Includes* ...
		- [Emergency Out-of-Hours](troubleshooting/emergency_outofhours.md)
		- [Power Up Equipment](troubleshooting/power_up.md)
		- [Power Down Equipment](troubleshooting/power_down.md)<br />
		- See also full [MEG Power Shutdown/Restart](troubleshooting/shutdown_restart.md) as required.
		
	***<span style="color:red">Note:</span> Not ALL equipment should be shut down at End-of-Day*** </br />
	
	- [Usual Problems, Probable Solutions](troubleshooting/problems_solutions.md) - *usually, but not limited to, out-of-hours/overnight*


</div>

!!! info "CHBH Sharepoint Pages"

    These pages contain user lead and public facing information at CHBH. For full details on CHBH facilities, processes, project codes, approvals, ethics, finances, bookings and administration please see the CHBH Sharepoint pages (UoB SSO login required).
