# Welcome to the Diffuse Optical Tomography: Computational Models wiki!
Many thanks for registering your interest in the **Computational tools and models in diffuse optical tomography** which will be delivered on Monday 16th and Tuesday 17th of December 2024, at the University of Birmingham.

## Description
The aim of this workshop is to cover the basics of light/tissue interaction as applied in Diffuse Optical Tomography (DOT) and functional Near Infrared Spectroscopy (NIRS). Specifically, we will concentrate on computational models of light propagation in tissue and explain the wide range of data-sciences as applied to parameter recovery and tomographic imaging. The workshop will also contain a set of hands-on activities to help attendees develop numerical modeling skills and parameter recovery algorithms.

## Target audience
This workshop is targeted at the researchers from a wide spectrum of experience and disciplines. Understanding that the development and utilization of DOT/NIRS is a multi-disciplinary field, in this workshop we will cover the basic physical sciences needed to maximise on the information being presented. Scientists, engineers, clinicians, technicians, or managers interested in developing and expanding their knowledge of diffuse optics and its applications with a view of either development and/or utilization of this technology in translational applications. Undergraduate training in engineering, science, or math and a basic knowledge of science is assumed. 

The workshop is currently **limited to a maximum of 20 attendees**, including speakers & organisers.

## Format
The meeting follows an almost traditional workshop format, that is a set of lectures and hands-on exercises.
* Each lecture will provide the details/theory of the topic, which is then followed by some exercises to help you explore these in practice.
* There will be a general talk on the applications of DOT/NIRS on Day 2
* Attendees are encouraged to **flash-present** their scientific work in the format of 3 slides/3 minutes.
* Workshops will be facilitated by the organisers & invited speakers
* There will be a **social event** (dinner + drinks) on the evenings of Days 1
* Lunch will be provided on both days

To make this workshop a success, you are invited to contribute actively to the sessions & the aims of the workshop as a whole. Ideally, you will be comfortable to ask questions and contribute through out these 2 days.

<!--
## Hackathons
For each hackathon session you will be grouped with 4-5 other attendees at a large table. You will have a facilitator to outline the aims of the session & provide guidance where needed.

Each hackathon will last 60 minutes, during which you will receive a briefing (~5 minutes), review existing materials (~10 minutes), discuss the materials & decide what to revise &/or contribute (~15 minutes), & complete the main tasks of reaching consensus on & updating or writing materials (~20 minutes). In the final 5-10 minutes you will write briefing notes for the following group.

Over the workshop you will take part in 8 hackathon sessions, one on each of four themes, across Day 1 (material generation) & Day 2 (writing). In total, attendees will make over 400 hours' contributions to the generation of guidance materials for TMS researchers.
-->


## Preparation and reading
To achieve the aims of the workshop you should prepare so that you can 'hit the ground running' when you arrive. Please do as much of the following before you arrive. Get in touch if you do not have free access to the readings.

**1. Background reading**:
* A brief review on the history of NIRS - [Ferrari and Quaresima 2012](https://doi.org/10.1016/j.neuroimage.2012.03.049)
* Fun with Light - [Yodh & Boas 2003](https://tinyurl.com/fun-light)
* NIRFAST - [Dehghani et al 2008](https://doi.org/10.1002/cnm.1162)
* The Bible - [Arridge 1999](https://iopscience.iop.org/article/10.1088/0266-5611/15/2/022)
* Of Mice and Men - [Hillman 2007](https://doi.org/10.1117/1.2789693)
* Tissue monitoring & Imaging - [Durduran et al 2010](http://dx.doi.org/10.1088/0034-4885/73/7/076701)
* Image Reconstruction: A Review - [Okawa & Hoshi 2023](https://doi.org/10.3390/app13085016)

Papers on applications of DOT/fNIRS
* fNIRS Assessment - [Ono et al 2015](https://iopscience.iop.org/article/10.1088/1741-2560/12/6/066004)
* High-Density DOT and Brain mapping - [Eggebrecht et al 2014](https://doi.org/10.1038/nphoton.2014.107)
* DOT of Brain Activation - [Joseph et al 2006](https://doi.org/10.1364/AO.45.008142) 
* To BIDS or not to BIDS - [Luke et al 2025](https://www.nature.com/articles/s41597-024-04136-9)

**2. IT accounts / registrations**
We have chosen three very useful &/or popular apps to use for this workshop. Github & google are essential to meet the aims of the workshop. Eduroam connectivity is essential.
* **GitHub**: all workshop materials will be provided & developed on GitHub. If you are reading this, you know where it is. To contribute, you will need a GitHub account (& two-factor authentication). [Sign up!](https://github.com/join).
* **Eduroam**: essential for all your devices as mobile reception is not good at the venue. Your university should be subscribed [Sign up!](https://eduroam.org/)

**3. IT hardware**
To get the most from & contribute fully at the workshop, you will need:
* A **laptop** or other portable device on which you can edit GitHub and run Visual Studio or Juyter Notebook
* A **smartphone** to receive WhatsApp communications

**4. Software**
* The latest version of NIRFAST is developed under Python. To download, please see https://github.com/milabuob/nirfaster-FF
* The tutorial files `tutorials-workshop.zip` from the `Code` tab of this repository. 
* Depending on your preference, you may with to also Download VSCode: https://code.visualstudio.com/
* Download the Jupyter notebook extension for VSCode: launch your VS Code and type “jupyter notebook” in the extension search box. Select the first result (Jupyter) and click 'Install'.
* To test, you can try running one of the supplied tutorials.


We can help identify issues during one of the coffee/lunch breaks on Day 1.

<!--
## Code of conduct
We have adopted the code of conduct used by the [UK Sensorimotor24](https://www.uksensorimotor2024.co.uk/code-of-conduct-1) meeting in Cambridge 2024. The [code is reproduced here](https://github.com/TMSMultiLab/TMSMultiLab/wiki/CodeOfConduct).

## Venues
A map of the workshop venues (Lecture theatre, Atrium, Hackathon spaces, Laboratory) will appear here when confirmed.
-->
## Draft programme

| Day 1  |                                                                                    |          |            |             |
|--------|------------------------------------------------------------------------------------|----------|------------|-------------|
| Time   | Title                                                                              | Lecturer | Duration   | Type        |
| 10     | Introduction to Workshop                                                           |          | 15 minutes | Lecture     |
| 10:15  | Tissue Optics:                                                                     |          | 45 minutes | Lecture     |
|        | Why NIR                                                                            |          |            |             |
|        | Basic Tissue/light Interaction                                                     |          |            |             |
|        | Modes of system/devices                                                            |          |            |             |
| 11:30  | Computational Models of light propagation in Tissue                                |          | 60 minutes | Lecture     |
|        | RTE, DA                                                                            |          |            |             |
|        | Analytical: Beer-Lambert, Modified Beer-Lambert, Semi-infinite models              |          |            |             |
|        | Statistical: Monte Carlo                                                           |          |            |             |
|        | Numerical: Finite Elements: CW, FD and TR                                          |          |            |             |
|        | Data-types                                                                         |          |            |             |
| LUNCH  |                                                                                    |          |            |             |
| 13:00  | Introduction to NIRFAST                                                            |          | 30 minutes | Lecture     |
| 13:30  | Run examples to generate data using NIRFAST for simple models                      |          | 60 minutes | Hands-on    |
| COFFEE |                                                                                    |          |            |             |
| 15:00  | Basic Parameter Recovery                                                           |          | 30 minutes | Lecture     |
|        | Beer-Lambert                                                                       |          |            |             |
|        | Spatially Resolved Spectroscopy                                                    |          |            |             |
|        | Time Resolved: curve fitting                                                       |          |            |             |
| 15:30  | Basic Parameter Recovery: A hands-on study                                         |          | 90 minutes | Hands-on    |
|        |                                                                                    |          |            |             |
| Day 2  |                                                                                    |          |            |             |
| Time   | Title                                                                              | Lecturer | Duration   | Type        |
| 09:30  | Overview of Tomographic Imaging                                                    |          | 60 minutes | Lecture     |
|        | Basic principles of back-projections                                               |          |            |             |
|        | Effects of Scatter                                                                 |          |            |             |
|        | Model-based recovery                                                               |          |            |             |
|        | Jacobians                                                                          |          |            |             |
|        | Inversion                                                                          |          |            |             |
| 10:30  | A practical example of image reconstruction                                        |          | 90 minutes | Hands-on    |
|        | Voxel Sizes                                                                        |          |            |             |
|        | Number of measurement                                                              |          |            |             |
| LUNCH  |                                                                                    |          |            |             |
| 13:00  | Applications of Diffuse Optics: A research talk                                    |          | 60 minutes | Seminar     |
| 14:00  | Open Discussions and Questions                                                     |          | 90 minutes | Interactive |

## Location & travel
The workshop venue is a five-minute walk from the [University station](https://www.westmidlandsrailway.co.uk/stations/university-birmingham). It will take place in the Seminar room LG23 on the lower ground floor in the [School of Computer Science](https://www.birmingham.ac.uk/schools/computer-science) [address](https://www.birmingham.ac.uk/schools/computer-science/contact) Building Y9 on [this map](https://www.birmingham.ac.uk/documents/university/edgbaston-map-yellow-zone.pdf); [OpenStreetMap](https://www.openstreetmap.org/way/30852590); [GoogleMap](https://maps.app.goo.gl/dgvECAV14DmiskVH6).

Birmingham also has [buses](https://nxbus.co.uk/west-midlands) - number X21/X22 stops at University station. 
The workshop will take place in the Seminar room (LG23) on the lower ground floor of the School of Computer Science, Building Y9 in the attached map.


## Accommodation
To make the most of the workshop and contribute fully you will need two nights accommodation in Birmingham. The on-campus accommodation locations are 15-20 minutes walk from the workshop venue:  [Edgbaston Park Hotel](https://www.edgbastonparkhotel.com/) [(See in Google maps)](https://maps.app.goo.gl/bezqJozirii5bEqP9).

Birmingham has lots of other accommodation available for relatively low prices. The University is in Edgbaston. Nearby districts include Selly Oak & Harborne. 

There are many hotels within city centre, which is a short 10 minute train ride to the university (University Station). [More options.](https://all.accor.com/hotel/5678/index.en.shtml?utm_campaign=seo+maps&utm_medium=seo+maps&utm_source=google+Maps)


## Costs & funding
The workshop is free to attend. Lunch & non-alcoholic drinks will be provided during both days. You will need to pay for your own dinner & drinks at the social events.

The main workshop costs (invited speakers travel & accommodation, lunch & refreshments) are kindly being funded by the [Perception, Language, and Action Theme](https://www.birmingham.ac.uk/research/engineering-sciences/computer-science) and by [National Institute of Neurological Disorders and Stroke](https://www.ninds.nih.gov/), through NINDS U24NS136402.

