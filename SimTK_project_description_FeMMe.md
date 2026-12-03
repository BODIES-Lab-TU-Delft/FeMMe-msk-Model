# SimTK Project Description - FeMMe

## Project name
FeMMe - Female-based Musculoskeletal Model of the Lower Extremity

## Short description (SimTK tagline, max ~150 characters)
Female-based OpenSim model of the lower extremity, built from MR images, as an alternative to male-based models such as RAJAG.

## Full description

Most lower-limb musculoskeletal models are derived from male anatomy and are scaled to fit female participants. However, women differ from men in pelvic and hip geometry, segment mass distribution and muscle properties, and these differences are not proportional, so scaling may not adequately represent female individuals.

FeMMe is a female-based OpenSim model of the lower extremity. It is based on the MR images and 3D surface scan of one young adult female participant (29 y, 171 cm, 64.5 kg). She was selected from a dataset of nine females (age 28.1 ± 2.8 yr, height 172.8 ± 4.4 cm, weight 63.5 ± 6.0 kg) as representative of females aged 20-35 years.

Bone geometry, joint coordinate systems (STAPLE toolbox), segment inertial properties, muscle paths and maximum isometric forces were obtained from the MR images. A skin marker set was defined from the 3D surface scan.

To demonstrate its use, FeMMe and RAJAG were scaled to a second female participant and compared with a personalised skeletal model of this participant during sit-to-walk:
The generalisability of FeMMe across women remains to be established.

**Contents:**
- OpenSim models (.osim) with inline documentation: symmetric and asymmetric versions, each with skin markers or bone markers
- Bone geometry meshes (Geometry_files/)
- README with usage instructions and citation information

**Requirements:** OpenSim 4.5 or later.

