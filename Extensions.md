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
### Pharmaceutical dose form 
(possibly extension needed for dose form type or different dose forms for one product)
### Unit of presentation
 (if used as an independent characteristic)
### Package type (container)
### Pack size
 (corresponds to totalAmount, but needed on different layers to describe pack size such as "5 vials of 3ml each"

### Administration device 
(reference from .item)
### Strength type 
(modelling not clear for the profile)


## Extension on MedicationRequest

### Quantity of prescribed products 
(number of packages or manufactured items of product).