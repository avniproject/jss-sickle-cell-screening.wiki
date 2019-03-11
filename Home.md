# Reports 

## List of Reports-
1. [Count of all ANC/Non-ANC](https://github.com/OpenCHS/jss-sickle-cell-screening/wiki/Home/#1-count-of-all-ancnon-anc)
2. List of all registered Beneficiaries.
3. Relative Screening Report
4. New Enrolment(screened) Vs Diseased
5. Report for Users
6. Sample Status(Pending Sample)
7. Uncoaded Villages

### 1. Count of all ANC/Non-ANC:

**Title of the Report on Metabase :** [Count all ANC/Non-ANC](https://reporting.openchs.org/question/299)

**Criteria / Logic for data:**

This report shows the summary of genotype in the area in ANC and Non-ANC cases.

**Columns (along with logic for columns except the basic ones):**

| Total Samples Collected (Screened) | +ve in Solubility | -ve in Solubility | AA | AS | SS | Beta thal | Other|
|------------------------------------|-------------------|-------------------|----|----|----|-----------|------|
| ANC| Total ANC cases found solubility +ve in the area| Total ANC cases found solubility -ve in the area| Total ANC cases found with `AA` genotype in the area| Total ANC cases found with `AS` genotype in the area| Total ANC cases found with `SS` genotype in the area| Total ANC cases found with `Beta Thal` genotype in the area| Total ANC cases found with `Other` genotype in the area
| Non-ANC| Total Non-ANC cases found solubility +ve in the area| Total Non-ANC cases found solubility -ve in the area| Total Non-ANC cases found with `AA` genotype in the area| Total Non-ANC cases found with `AS` genotype in the area| Total Non-ANC cases found with `SS` genotype in the area| Total Non-ANC cases found with `Beta Thal` genotype in the area| Total Non-ANC cases found with `Other` genotype in the area

**Filter:** The filter can be applied on the dates i.e. the user can select the start and end date may be a week or a month and based on that date user will see the numbers/data.

### 2. List of all registered Beneficiaries:

**Title of the report in Metabase:** [Line list of all Registered Beneficiaries](https://reporting.openchs.org/question/218)

**Criteria / Logic for data:** In this report all the individuals in the system will be there in the list.

|Columns| Description |
|-------|-------------|
Name | Name of beneficiary register in the system |
Caste | 
Husband/Father Name | Husband or Father name of Beneficiary
DOB | Date of birth of beneficiary
Age | Age of the beneficiary
Gender | Gender of Beneficiary
Block | Block or Tehsil of the beneficiary
Village | Village of the beneficiary
Address | Complete address of the beneficiary
Aadhar Number | Aadhar Number of beneficiary
Enrolment Number | Enrolment Number of beneficiary that has been assigned to her/him at the time of enrolment
Registration Date| Date when the person got registered in the system (sickle cell app)
Enrolment Date | Date when the person got enrolled in the sickle cell program in the sickle cell app
Phone Number | A contact number related to beneficiary
HB | Haemoglobin of the beneficiary
HB Range | HB range of the beneficiary
Blood Group | Blood group of beneficiary
Haemoglobin Genotype | Hemoglobin Genotype of the beneficiary
ANC/Non-ANC(Possible values: ‘ANC’, ‘NON-ANC’) | Write ANC or Non-ANC based on whether the beneficiary is currently pregnant or not.
Individual Id | Numeric Id that is assigned by system
Exited | The status of individual in the program whether exited or not form the program.

**Filter:** Village , Block, Name, Enrolement Number.
