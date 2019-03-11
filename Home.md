# Reports 

## List of Reports-
1. Count of all ANC/Non-ANC
2. List of all registered Beneficiaries.
3. Relative Screening Report
4. New Enrolment(screened) Vs Diseased
5. Report for Users
6. Sample Status(Pending Sample)
7. Uncoaded Villages

### 1. Count of all ANC/Non-ANC:

**Title of the Report on Metabase :** [Count all ANC/Non-ANC](https://reporting.openchs.org/question/299)

### Criteria / Logic for data: ##  

This report shows the summary of genotype in the area in ANC and Non-ANC cases.

### Columns (along with logic for columns except the basic ones):

| Total Samples Collected (Screened) | +ve in Solubility | -ve in Solubility | AA | AS | SS | Beta thal | Other|
|------------------------------------|-------------------|-------------------|----|----|----|-----------|------|
| ANC| Total ANC cases found solubility +ve in the area| Total ANC cases found solubility -ve in the area| Total ANC cases found with `AA` genotype in the area| Total ANC cases found with `AS` genotype in the area| Total ANC cases found with `SS` genotype in the area| Total ANC cases found with `Beta Thal` genotype in the area| Total ANC cases found with `Other` genotype in the area
| Non-ANC| Total Non-ANC cases found solubility +ve in the area| Total Non-ANC cases found solubility -ve in the area| Total Non-ANC cases found with `AA` genotype in the area| Total Non-ANC cases found with `AS` genotype in the area| Total Non-ANC cases found with `SS` genotype in the area| Total Non-ANC cases found with `Beta Thal` genotype in the area| Total Non-ANC cases found with `Other` genotype in the area


### 2. List of all registered Beneficiaries:

**Title of the report in Metabase:** [Line list of all Registered Beneficiaries](https://reporting.openchs.org/question/218)

**Criteria / Logic for data: Show all the cases that are in process of screening or screened:**

|Columns| Description |
|-------|-------------|
Name | Name of beneficiary register in the system |
DOB | Date of birth of beneficiary
Gender | Gender of Beneficiary
Husband/Father Name | Husband or Father name of Beneficiary
Block | Block or Tehsil of the beneficiary
Village | Village of the beneficiary
Address | Complete address of the beneficiary
Registration Date| Date when the person got registered in the system (sickle cell app)
Enrolment Date | Date when the person got enrolled in the sickle cell program in the sickle cell app
Phone Number | A contact number related to beneficiary
ANC/Non-ANC(Possible values: ‘ANC’, ‘NON-ANC’) | Write ANC or Non-ANC based on whether the beneficiary is currently pregnant or not.
HB | Haemoglobin of the beneficiary
Blood Group | Blood group of beneficiary
Haemoglobin Genotype | Hemoglobin Genotype of the beneficiary


