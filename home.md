# SatBim Wiki

# Description

With increasing urbanization and mobility, the need for underground facilities and consequently efficient and safe design and construction techniques grows. The goal of the SATBIM project is to develop a multi-level simulation model for tunnel structure
interaction integrated in the framework of Building Information Modelling to support engineering decisions during
the project life cycle and to allow for the evaluation and minimization of risks on the existing infrastructure. SATBIM is and integrated platform for structural analysis, visualisation and optimization of the mechanized tunnelling process from early stages of the design over to the construction and the operation phase. The complete concept will be validated using
industrial data with reference real tunnel project. The output will have wide implication on technology with expected high academic and industrial impact.
![SATBIM concept](https://github.com/satbim/satbim/blob/master/doc/figures/concept_satbim_1.png)


# Tunnel information model
The main idea of the SATBIM project is to dynamically generate simulation models from a multi-level information model at the required LoD for the specific problem to be solved.  A realistic model to be applied during construction and in the design phase needs to represent all components of the tunnelling process relevant for the prognosis of the response of the surrounding soil during excavation. These components include:
* the segmental lining with the support measures applied at the tunnel face and at the tail void,
* the underground soil,
* the TBM and the hydraulic jacks,
* the existing infrastructure (e.g. buildings).

A concept for parametric and multi-level modelling of shield bored tunnels
within urban environments is developed using parametric BIM tools, particularly Revit
 and Dynamo. Each system component is developed in the information model for three LoDs
(high, medium and low) and used for automated generation of the numerical models for the
tunnel construction process and soil-structure interaction. The platform enables 
exible,
user-friendly generation of the tunnel structure for arbitrary alignments based on pre-defined
structural families for each component, supporting the design process and at the same time
providing an insight into stability and safety of the design.

## Multi-level approach

The appraisal of different design alternatives is essential for ensuring optimal designs. The current state of the art process is cumbersome and requires significant computing resources and time (process-oriented simulations including all details can take days or weeks to complete). However, in the conceptual phase, a designer often only needs approximate estimations for many different scenarios, e.g. tunnel track alternatives. To ensure a seamless workflow, the computation time should be minimised. If preliminary analysis (with consideration of uncertainties) indicates the potential for hazards, a more detailed evaluation of the model is required. The approach of the SATBIM project fulfils these requirements by dynamically generating simulation models from BIM models at the required LoD for the specific problem to be solved. For example, minimising the overall risk of damage to buildings needs high LoD for structures (see figure below), while estimating stresses in the tunnel structure needs high LoD for lining but low LoD for buildings is sufficient.

![Multi level representation of tunnel components](https://github.com/satbim/satbim/blob/master/doc/figures/lods_building_lining.png)

## Components of the information model on different LoDs

A realistic model to be applied during the design and the construction phase needs to represent all components of the tunnelling process relevant for the prognosis of the response of the surrounding soil during excavation. These components include the soil, the TBM with its main components (e.g., thrust cylinders), the segmental lining, support measures at the tunnel face (slurry, earth muck or compressed air), the tail void grout, and existing infrastructure. The parametric families on different LoDs established in Revit are manipulated with custom nodes implemented in Dynamo, resulting in the BIM model as shown in Figure below.
![Information models on different LoDs](https://github.com/satbim/satbim/blob/master/doc/figures/tim_components.png)
## Generation of the information model
Combining all individual components on selected the LoDs (lining with its alignment and grouting, soil with excavation, TBM, and buildings), the complete tunnel information model is generated as shown in Figure below. For each component, individual local parameters (LoD, geometrical and material parameters) are defined. On the other hand, there are also global parameters that are shared by multiple components such as ring length, excavation radius, number of steps/slices, overburden, etc. These local parameters are keeping the consistency of the global model.

![Tunnel Information Model](https://github.com/satbim/satbim/blob/master/doc/figures/tim_model_1.png)

# BIM-based multi-level numerical modelling of the shield tunneling process
The simulation model for tunnelling is generated based on geometry and semantics from the design model exported by means of custom Dynamo nodes. The geometry of all individual components is exported in ACIS format, while the model semantics are exported to text files for each component separately, containing the local parameters, together with one main file containing the global parameters. Our newly developed tool “SatBimModeller” with a high degree of automation reads the geometry and semantic data, generates numerical model, setups and then executes the simulation model and post-processes the results for visualisation in the design tool.

![SATBIM flow](https://github.com/satbim/satbim/blob/master/doc/figures/satbim.png)


## Multi-level numerical models of the tunneling components
Figure below illustrates the numerical models for tunnel components equivalent to the corresponding information models shown in Figure in section "Components of the information model on different LoDs" . On LoD 1, the soil is modelled applying a non-structural model (using the subgrade reaction method), while on LoD 2 and 3, structural elements are used: the geometry is a substitute soil domain for LoD 2, while for LoD 3, detailed geometry is imported in a CAD format. 

For the tunnel structure on LoD 1, a non-structural model (volume loss method) is applied. On LoD 2, the tunnel lining is represented with structural rings installed step by step, while on LoD 3, the lining ring consists of individual segments. 

On LoD 1, the TBM is modelled with a displacement control approach; on LoD 2 as a solid deformable body interacting with the soil through the contact interface, while on LoD 3, a more detailed structural model is implemented.

For the built environment, in case of the simplest representation (LoD 1), buildings are modelled with a substitute dead load acting on the soil surface, while structural models are used on LoD 2 and LoD 3, where either a substitute or a detailed structural models are employed.
![Multi-level numerical models](https://github.com/satbim/satbim/blob/master/doc/figures/num_components.png)

## Automatic generation of the simulation models based on design in BIM

The simulation model for tunnelling is generated based on geometry and semantics from the design model exported by means of custom Dynamo nodes. The geometry of all individual components is exported in ACIS format, while the model semantics are exported to text files for each component separately, containing the local parameters, together with one main file containing the global parameters. Our newly developed tool “SatBimModeller” with a high degree of automation reads the geometry and semantic data, generates numerical model, setups and then executes the simulation model and post-processes the results for visualisation in the design tool.


![Automatic_workflow_generation_of_tunnel](https://github.com/satbim/satbim/blob/master/doc/figures/automatic_large_new.png)


Figure below shows how SATBIM is used to automatically generate information and numerical models based on available  i) geological data of the soil, ii) tunnel design, including tunnel alignment and tunnel structure, iii) TBM geometry and iv) a City model. The plaform enabels:
* Automatic workflow from CAD over Revit to design assessment
* Combining individual components on selected LoDs
* Exporting geometry and semantics for feneration of the simulation model using SatbimModeller
* Exploration of design alternatives

![SATBIM flow for 1km section with City model](https://github.com/satbim/satbim/blob/master/doc/figures/satbim_city.png)

# Visualization of structural assessment in BIM

Real-time assessment of the design alternatives in terms of soil-structure interaction effects on multi-user multi-touch video wall is enabled. Utilizing the latest technology like a multi-touch multi-user video wall (shown in Figure below), the design alternatives can be evaluated directly to support design, collaboration and decision making in important meetings, for example with investors.

![Multi-user multi-touch video wall](https://github.com/satbim/satbim/blob/master/doc/figures/video_wall.jpg)

# BIM-to-IGA assesment of tunnel lining

Further developments, include the extension of the devised framework by utilizing the advantages of high-order geometry definition of the lining structure in the design software to generate higher-order and higher-continuity numerical models, maximizing the computational and modelling efficiency. A fully automatized design-through-analysis workflow solution for segmented tunnel lining was developed based on a fully parametric design model developed as a Revit plugin and an isogeometric B-Rep analysis software (IBRA), connected through an interface implemented with the Revit plugin Dynamo. •	This application enables assessment of large tunnel sections (>300 m) which are parametrically generated and analysed based on given alignment and design parameters. Whole design-through-analysis workflow takes less than 10 min for geometry generation, reconstruction and calculation of the model.

![BIM-to-iga lining](https://github.com/satbim/satbim/blob/master/doc/figures/example3.png)



# Publications
## Technical report
* J. Ninic, SATBIM: Simulations for multi level Analysis of interactions in Tunnelling based on the Building Information Modelling technology. 2019. [pdf](https://github.com/satbim/satbim/blob/master/doc/report/satbim_public.pdf)

## Journal publications
* J. Ninic, C. Koch and J. Stascheit, An integrated platform for design and numerical analysis of shield tunnelling processes on different levels of detail, Advances in Engineering Software, 2017.[pdf](https://github.com/satbim/satbim/blob/master/doc/papers/aes2017.pdf)
* J. Ninić, H.G. Bui, C. Koch and G. Meschke, “Computationally efficient simulations in urban mechanized tunnelling based on multi-level BIM models“, Journal of Computing in Civil Engineering, 2019. [pdf](https://github.com/satbim/satbim/blob/master/doc/papers/jcce_ninc_accepted.pdf)
* J. Stascheit, J. Ninić, G. Meschke, F. Hegemann and U. Maidl. Building Information Modelling in mechanised shield tunnelling – A practitioner's outlook to the near future Geomechanik und Tunnelbau. 11(1), 34-49, 2018. [pdf](https://github.com/satbim/satbim/blob/master/doc/papers/Stascheit_et_al-2018-Geomechanics_and_Tunnelling.pdf)
* J Ninić, C Koch, A Vonthron, W Tizani, M König. Integrated parametric multi-level information and numerical modelling of mechanised tunnelling projects. Advanced Engineering Informatics vol 43, 2020. [pdf](https://github.com/satbim/satbim/blob/master/doc/papers/1-s2.0-S1474034619305841-main.pdf)
* J. Ninić, H.G. Bui and G. Meschke, BIM-to-IGA: A fully automatic design-through-analysis workflow for segmented tunnel linings, Advanced Engineering Informatics vol 46, 2020. [pdf](https://github.com/satbim/satbim/blob/master/doc/papers/bim_iga_lin_accepted.pdf)
* J. Ninić, A. Alsahly, A. Vonthron, H.G. Bui, C. Koch, and M. König, G. Meschke. “From digital models to numerical analysis for mechanised tunnelling: a fully automated design-through-analysis workflow” Tunnelling and Underground Space Technology, vol 107, 103622, 2021. [pdf](https://github.com/satbim/satbim/blob/master/doc/papers/tust_si_final-compressed.pdf)
* H.G. Bui, J. Ninić, N.A Do, D. Dias and G. Meschke, “A Variationally Consistent Hyperstatic Reaction Method for Tunnel Lining Design”, International Journal for Numerical and Analytical Methods in Geomechanics (IF 4.2) 46: 205– 217, 2022. [pdf](https://github.com/satbim/satbim/blob/master/doc/papers/tnw_vhrm_rev1.pdf)
* J. Ninic, A. Gamra and B. Ghiassi, “Real-time assessment of tunnelling-induced damage to structures within the Building Information Modelling framework”. Underground Space  (IF 5.3) 46: 205– 217, 2022. [pdf]
(https://github.com/satbim/satbim/blob/master/doc/papers/US_SSI_R1.pdf)

## Conference proceedings
* J. Ninic and C. Koch. Parametric multi-level tunnel modelling for design support and numerical analysis, IV International Conference on Computational Methods in Tunneling and Subsurface Engineering (EURO:TUN 2017), Innsbruck, Austria, pp. 169-176 2017. [pdf](https://github.com/satbim/satbim/blob/master/doc/papers/eurotun2017.pdf)
* H.G. Bui, A. Alsahly, J. Ninic and G. Meschke. BIM-based Model Generation and High Performance Simulation of Soil-Structure Interaction in Mechanized Tunnelling. Parallel, Distributed, Grid and Cloud Computing for Engineering (PARENG 2017), Pécs, Hungary,  2017. [pdf](https://github.com/satbim/satbim/blob/master/doc/papers/bui_et_al.pdf)
* J. Ninic, C. Koch and W. Tizani. Parametric information modelling of mechanised tunnelling projects for multi-level decision support. 24th International Workshop on Intelligent Computing in Engineering (EG-ICE), UoN, UK, 2017. [pdf](https://github.com/satbim/satbim/blob/master/doc/papers/Final.pdf)
* J. Ninić, Ch. Koch and W. Tizani, “Meta Models for Real-Time Design Assessment Within an Integrated Information and Numerical Modelling Framework”, Advanced Computing Strategies for Engineering, Lecture Notes in Computer Science, 10836 . pp. 1-18. ISSN 0302-9743, 2018. [pdf](https://github.com/satbim/satbim/blob/master/doc/papers/egice18_Ninic_Koch_Tizani_R1.pdf)
* J. Ninić, H.G. Bui and G. Meschke, “Parametric Design and Isogeometric Analysis of Tunnel Linings within the Building Information Modelling Framework”, 26th International Workshop on Intelligent Computing in Engineering EG-ICE, Leuven, Belgium, 2019. [pdf](https://github.com/satbim/satbim/blob/master/doc/papers/eg-ice19_paper19.pdf)
* Hegemann, F., Stascheit, J., Maidl, U., & Ninić, J. Application of Building Information Modelling in a tunnelling project and a data exchange with a process controlling software. In Underground Construction Prague 2019, 2019. [pdf](https://github.com/satbim/satbim/blob/master/doc/papers/uc-2019-session-5-oral-04-stascheit_final.pdf)

## Book Chapter
* F. Hegemann, J. Ninić, G. Meschke, J. Stascheit and U. Maidl. Einsatzmöglichkeiten von Building Information Modelling in der Planungs- und Bauphase im maschinellen Schildvortrieb. In: Taschenbuch für den Tunnelbau 2019 Ernst & Sohn. [pdf](https://github.com/satbim/satbim/blob/master/doc/papers/TbT2019_final.pdf)
