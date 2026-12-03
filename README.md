# FeMMe: Female-based Musculoskeletal Model of the Lower Limb

**Authors:** Y. Gouka¹, J. Cueto Fernandez¹, A. K. Silverman²˒³, E. van der Kruk¹
							            

¹ Department of Biomechanical Engineering, Delft University of Technology, Delft, The Netherlands  
² Department of Mechanical Engineering, Colorado School of Mines, Golden, CO, USA  
³ Quantitative Biosciences and Engineering, Colorado School of Mines, Golden, CO, USA

**Reference:** Gouka, Y., Cueto Fernandez, J., Silverman, A. K., & van der Kruk, E. (2026). FeMMe: A female-based musculoskeletal model of the lower limb.

---

## What is FeMMe?

Most lower-limb musculoskeletal models are derived from male anatomy and are scaled to fit female participants. FeMMe is a female-based OpenSim model of the lower extremity. It follows the modelling approach of the widely used RajagopalLaiUhlrich2023 model (RAJAG; Rajagopal et al., 2016; Lai et al., 2017; Uhlrich et al., 2022), but is based on the MR images and 3D surface scan of one female participant. The participant was selected from a dataset of nine young adult women (age 28.1 ± 2.8 years, height 172.8 ± 4.4 cm, body mass 63.5 ± 6.0 kg) because her anthropometry best represented women aged 20–35 years.

Built from the participant's data:
- Bone geometry: segmented from the MR images.
- Joint coordinate systems: derived from the bone geometry with the STAPLE toolbox.
- Segment inertial properties: computed from bone, muscle and fat/skin meshes.
- Muscle paths: defined on the MR images.
- Maximum isometric forces: from muscle volumes segmented on the MR images.
- Skin marker set: defined from the 3D surface scan.

Optimal fibre length and tendon slack length were derived from RAJAG. Most wrapping surfaces were adopted from scaled RAJAG, and the patellofemoral kinematics were adopted from RAJAG and manually adjusted to the FeMMe femur. The patella mass was set to 0.1 kg and its inertia tensor was adopted from RAJAG, scaled to this mass. The paper gives the full description and a comparison with RAJAG.

---

## Files

| File | Description |
|------|-------------|
| `FeMMe_genericmodel_annotated.osim` | FeMMe, bilaterally symmetric, with skin markers from the 3D surface scan |
| `FeMMe_genericmodel_annotated_bonemarkers.osim` | as above, with markers on the bony landmarks |
| `FeMMe_asymmetric_skinmarkers.osim` | asymmetric version with skinmarkers |
| `FeMMe_asymmetric_bonemarkers.osim` | asymmetric version with bone markers |
| `Geometry_files/` | bone meshes (`.obj`) from the MR image segmentation |
| `README.md` | this file |
| `LICENSE` | license |

The `.osim` files contain comments that explain the model (coordinate system, sources of the parameters, sign conventions). OpenSim removes these comments when a model is saved again.

---

## Model structure

- **13 bodies:** 11 segments (pelvis and, per leg, femur, tibia, talus, calcaneus and toes) and the left and right patella.
- **13 joints:**
  - ground–pelvis (6 DOF);
  - per leg: hip (3 DOF), knee (1 DOF), ankle (1 DOF), subtalar (1 DOF), metatarsophalangeal (1 DOF) and patellofemoral;
  - patella motion is prescribed as a function of knee flexion.
- **80 muscles:** Millard2012EquilibriumMuscle, 40 per leg, with the same set and names as RAJAG.
- **36 markers:** 24 skin markers (or bone markers) and 12 virtual markers.
- **Lower extremity only:** no torso or upper body.

**Segment masses** (symmetric model, per side where applicable):

| Segment | Mass (kg) |
|---------|-----------|
| Pelvis | 11.675 |
| Femur | 11.091 |
| Tibia | 3.892 |
| Talus | 0.288 |
| Calcaneus | 0.580 |
| Toes | 0.290 |
| Patella | 0.100 (set manually) |

- Units: metres, kilograms, newtons, radians.

---

### Requirements
- OpenSim 4.5 or later
- `Geometry_files/` in the same folder as the `.osim` file

### Opening the model
1. Open OpenSim.
2. Choose `File → Open Model` and select one of the `.osim` files.
3. The bone meshes load automatically when `Geometry_files/` is present.

### Typical pipeline
```
Static trial (.trc)  ->  Scale Tool  ->  Inverse Kinematics  ->  Inverse Dynamics  ->  Static Optimization
```
FeMMe can be scaled to other (female) participants with the OpenSim Scale Tool.

---

## Known limitations

- The model is based on one participant; its generalisability across women remains to be established.
- The symmetric model is a simplification: the left leg was mirrored to obtain the right leg.
- The patellofemoral kinematics were adopted from scaled RAJAG and adjusted by visual inspection. Refine them for studies on patellofemoral mechanics.
- Optimal fibre length and tendon slack length were derived from the male-based RAJAG model; no female-specific values were available.
- Wrapping spheres for m. psoas and m. iliacus may not function optimally at end ROM. 

---


## Citation

If you use FeMMe, please cite:

> Gouka, Y., Cueto Fernandez, J., Silverman, A. K., & van der Kruk, E. (2026). FeMMe: A female-based musculoskeletal model of the lower limb. 

and the tools and models it is built on:

> Modenese, L., & Renault, J.-B. (2021). Automatic generation of personalised skeletal models of the lower limb from three-dimensional bone geometries. *Journal of Biomechanics*, 116, 110186. https://doi.org/10.1016/j.jbiomech.2020.110186

> Modenese, L., Ceseracciu, E., Reggiani, M., & Lloyd, D. G. (2016). Estimation of musculotendon parameters for scaled and subject specific musculoskeletal models using an optimization technique. *Journal of Biomechanics*, 49(2), 141–148. https://doi.org/10.1016/j.jbiomech.2015.11.006

> Rajagopal, A., Dembia, C. L., DeMers, M. S., Delp, D. D., Hicks, J. L., & Delp, S. L. (2016). Full-body musculoskeletal model for muscle-driven simulation of human gait. *IEEE Transactions on Biomedical Engineering*, 63(10), 2068–2079. https://doi.org/10.1109/tbme.2016.2586891

> Lai, A. K. M., Arnold, A. S., & Wakeling, J. M. (2017). Why are antagonist muscles co-activated in my simulation? A musculoskeletal model for analysing human locomotor tasks. *Annals of Biomedical Engineering*, 45(12), 2762–2774. https://doi.org/10.1007/s10439-017-1920-7

> Uhlrich, S. D., Jackson, R. W., Seth, A., Kolesar, J. A., & Delp, S. L. (2022). Muscle coordination retraining inspired by musculoskeletal simulations reduces knee contact force. *Scientific Reports*, 12, 9842. https://doi.org/10.1038/s41598-022-13386-9

> The MathWorks Inc. (2024). MATLAB version: 24.2.0.2740171 (R2024b), Natick, Massachusetts: The MathWorks Inc. https://www.mathworks.com 
---

## License

See `LICENSE`.

## Contact

For questions about the model, contact the BODIESlab at TU Delft.
