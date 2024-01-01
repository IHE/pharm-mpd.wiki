This page gives an overview of common extensions needed for Medication and MedicationRequest resources. Proposals are listed by logical model data elements, explanation and examples of European national and crossborder requirements/implementations are provided as justification for change request. National implementations are of ePrescription or Medication Lists, as the latter are usually more or less dependent on national ePrescription system.

## Extension on Medication

### Name of the medicinal product
**Justification:**  
Data element is present in eHealth Network guidelines for ePrescription and Patient Summary. It is already implemented in MyHealth@EU services as an independent data element in CDA. As crossborder medication does not take its concepts from a controlled vocabulary, the code of the product is typically provided as identifier and name of the product is clearly the name of the marketed product (present only for branded products). This data element is likely to be included in European EEXHR data exchange format, which will be mandatory for all EHRs.

**National implementations:**  
* **Finland**: product name (valmisteen nimi) is provided as simple extension on Medication ([link](https://simplifier.net/PrescriptionR4/Drug/~overview)).
* **Sweden**: product name is part of a complex extension 'Article info' on Medication ([link](https://simplifier.net/SwedishNationalMedicationList/NLLArticleInfo/~overview)). Also, historical product names are profiled with the usage period.
* **The Netherlands**: product name is provided in code.text, and it is meant for products that do not have a code ([link](https://simplifier.net/medicationprocess/mppharmaceuticalproduct)).
* **Switzerland**: product name is in code.text while code is not mandatory and is used for classifications as well ([link](https://build.fhir.org/ig/hl7ch/ch-emed/branches/master/StructureDefinition-ch-emed-medication.html)).
* **Estonia**: product name is simple extension ([link](https://simplifier.net/ee-tis/ee-tis-medicinal-product-name)).

**Technical considerations:**  
Name as a separate data element is needed as current implementations show it's either used as an extension or in code.text where it can not always be considered the correct use of the data element. 
When defining the extension, crossborder and/or multilanguage implementations could be considered, and extra elements for refining name type and name language could be defined. This would also correspond to ISO IDMP.

### Product classification
**Justification:**  
Product classification is present in eHealth Network guidelines for ePrescription and eDispensation and it's used for WHO ATC classification of the product. It is already implemented in MyHealth@EU services as an independent data element in CDA: currently for ATC, but potentially for PhPID in the future.
In national implementation of prescription and medication lists, product classification element is needed for a variety of different classifications, ATC being the most international one. One product may have several different classifications, all needed to be present at the same time. Therefore, the extension should be repeatable (sliceable).  

**National implementations:**  
* **Switzerland:** ATC is expected under code.coding. ([link](https://build.fhir.org/ig/hl7ch/ch-emed/branches/master/StructureDefinition-ch-emed-medication.html)).
* **Sweden:** Multiple data elements are used that could be considered different classifications - for example "productType" under one complex extension (nllArticleInfo) or "narcoticClassification" under another complex extension (nllArticleRegulations). ATC is expected under code.coding. ([link](https://simplifier.net/swedishnationalmedicationlist/nllmedication))  
* **Finland:** Multiple simple extensions for different classifications - typeOfMedicinalProduct, CNSdrug. ATC is expected under code. ([link](https://simplifier.net/prescriptionr4/metadatamedicationv001))
 
**Technical considerations:**  
Using ATC in .code element is common practise but not in line with FHIR guidance for product information (https://build.fhir.org/product). Other categories are provided in extensions. For additional classification a data element (or common extension) like .classification or .category is needed. This should have a cardinality of 0..* to allow slicing and using multiple categories for one product. 

### Pharmaceutical dose form 
(possibly extension needed for dose form type or different dose forms for one product)

### Unit of presentation
Data element is present in eHealth Network guidelines for ePrescription and eDispensation
Extension is only needed if used as an independent characteristic. Low priority.

### Package type (container)
Package type (container type) is present in eHealth Network guidelines for ePrescription and eDispensation and it is implemented in MyHealth@EU services as an independent data element in CDA. However, it is a data element often dismissed by member states.

### Pack size - containedQuantity

**Justification:**  
eHealth Network guidelines for ePrescription and eDispensation include data element Pack Size which is described as a class or a requirement rather than a single element. This means that the pack size should be described in a way that packages containing liquids in smaller containers or multiple different items should be modelled accordingly.  
Overall pack size (number of items) corresponds to Medication.totalAmount. When the package contains multiple different items, layered modelling is needed.  
In case of liquids totalAmount is needed to show the number of items (5 vials), but the size of each item is also needed (3ml vial) - thus, an extension 'containedQuantity' is needed on item level.  
totalAmount does not match the European Medicines Agency's way of expressing Pack Size. It is worth considering if totalAmount should be repeatable to allow easier transformation from regulatory/registry information to clinical/logistical.

**National implementations:**
* **Estonia**: Size of contained manufactured item is defined as a simple extension ([link](https://simplifier.net/ee-tis/ee-tis-size-of-item)).



### Administration device 
(reference from .item)
### Strength type 
(modelling not clear for the profile)


## Extension on MedicationRequest

### Quantity of prescribed products 
(number of packages or manufactured items of product).