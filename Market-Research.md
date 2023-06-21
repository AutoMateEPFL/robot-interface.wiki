# Competition Analysis
To identify our market niche, we're performing a competitive analysis. Currently, we view our product as a system for manipulating and visually examining Petri plates.


## Identification of Competitors
The following companies have been found to have a similar product idea or business case

### [PetriJet](https://tu-dresden.de/ing/maschinenwesen/int/forschung/bioverfahrenstechnik/bt_projekte/petrijet?set_language=en)
This is the competitor with the product with the highest similarity in the business case. Their Platform transports petri dishes from one stack to an imaging location and from the imaging location to the second stack. The system was first developed and [published](https://www.sciencedirect.com/science/article/pii/S247263032201487X) by the University of Dresden.

<p align="center">
<img src="https://github.com/AutoMateEPFL/robot-interface/assets/16036727/cb452258-9308-4c47-b768-ea0bc0ee334c" width="500">
</p>

A second version of this robot can be seen below, with an added encapsulation and replacing the vacuum picker with a gripper.

<p align="center">
<img src="https://github.com/AutoMateEPFL/robot-interface/assets/16036727/5513184d-cc20-4a68-b64f-c14ddb36a837" width="500">
</p>

Since the publication of this first robot, they have developed a bigger platform for handling more Petri dishes designed for water quality analysis, as shown in the picture below. This system was also developed and [published](https://www.researchgate.net/publication/353369909_A_Flexible_System_for_Stepwise_Automation_of_Microbial_Testing_of_Drinking_and_Process_Water) by the [Smart Lab systems](https://tu-dresden.de/ing/maschinenwesen/int/das-institut/bioverfahrenstechnik-biotechnologie/SmartLab-Systeme) of the university Dresden.

<p align="center">
<img src="https://github.com/AutoMateEPFL/robot-interface/assets/16036727/0d08a9dd-0cec-4a8e-8d76-cb58064ca826" width="500">
</p>

### [Scirobotics](https://scirobotics.com/)
This company from Israel provides smart add-ons for the automation system that Tecan offers. They offer the following add-on capabilities relevant to our business case:

<p align="center">
<img src="https://github.com/AutoMateEPFL/robot-interface/assets/16036727/d10fbcaf-92d9-47a9-9e9a-9745033fc9d2" width="500">
</p>

* Colony Picker
* Fluorescence picking
* Spiral Plater
* Colony counter
* Petri Dish Carousel

## Comparison Product, Price, Place & Promotion

### PetriJet
* Product: Their product specializes in applying image analysis for Petri dishes. It doesn't offer the flexibility to expand to other applications
* Pricing: Not known. Would have to ask them. But the prototype looks reasonably priced. 
* Place: Based in Dresden, they have access to almost the same markets.
* Promotion: I could find a company promoting or selling this product.

### Scirobotics
* Product: Their AutoCount Standalone is similar to our product. The big difference is that you need another robotic arm with their data acquisition platform.
* Pricing: Not known. But it seems to be targeted to a higher price level as it is targeted as an add-on for the Tecan platform. 
* Place: Located in Israel, they have harder access to the Swiss market.
* Promotion: They advertise their product over the company website. 

In the following, we tried to quantify some of the characteristics of our product and the products of the competitors. Where ten is the best and one is the worst rating

|   	| We 	|PetriJet   	| Scirobotics  	|
|---	|---	|---	|---	|
|  Ease of Use	|   ?	| ?  	|   ?	|
|  Place 	|   10	|  8 	|  6 	|
|  Pricing	|   10	|  9 	|  4 	|
|  Maturity 	|   0	|  5 	|  8	|
|  Flexibility  |   8	|  3 	|  6	|


## Conclusion
Opinion Silvio: The next step is to contact the developers of the PetriJet and understand why it is not commercially available as it is the product closest to ours. Was there no demand? Did they try to sell it, or was it just a research project? It would also be interesting to know how easily their product is. 

The advantage we could have over the PetriJet is that our setup has more flexibility.





# Patent Research

In this section, all patents that could be relevant to our product are collected. The product for which the patent is used does not necessarily have to be a competitor for our business case.

## [Opentrons](https://opentrons.com/)
We identified Opentrons as the company with a Product the closest to ours. They are currently filing the following [patents](https://patents.google.com/?q=(opentrons)&assignee=Opentrons+LabWorks+Inc.):

* A Method for calibrating the pipet and other operations involving the pipette
* A Method for rapid throughput diagnosis
* A time-of-flight System for checking the presence of a pipette
* Systems and methods for facilitating generation and deployment of machine learning software applications
* Methods for codon optimization and uses thereof
* Methods and compositions for controlling release factor activity and uses thereof

The [software stack](https://github.com/Opentrons) from operons is licensed under Apache License 2.0. 

Permissions:
* Commercial use
* Modification
* Distribution
* Patent use
* Private use

Limitations:
* Trademark use
* Liability
* Warranty

So there wouldn't be any restrictions to use their code in our product as long as we have License and copyright notice. 

## [abiobot](https://www.abiobot.io/)
This company was planning to use the Opentrons platform and integrate computer vision and language models to make the platform easier to control. They filed for a [patent]() on this, which they abandoned. The website also looks like it was not kept up to date.


