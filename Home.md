# Reports 

## List of Reports-
[1. Count of all ANC/Non-ANC](https://github.com/OpenCHS/jss-sickle-cell-screening/wiki/Home/#1-count-of-all-ancnon-anc)

[2. List of all registered Benificiaries](https://github.com/OpenCHS/jss-sickle-cell-screening/wiki#2-list-of-all-registered-beneficiaries)

[3. Relative Screening Report](https://github.com/OpenCHS/jss-sickle-cell-screening/wiki/Home/#3-relative-screening-report)

[4. New Enrolment(screened) Vs Diseased](https://github.com/OpenCHS/jss-sickle-cell-screening/wiki/Home/#4-new-enrolmentscreened-vs-diseased)

[5. Report for Users](https://github.com/OpenCHS/jss-sickle-cell-screening/wiki/Home/#5-report-for-users)

[6. Sample Status (Pending Sample)](https://github.com/OpenCHS/jss-sickle-cell-screening/wiki/Home/#6-sample-statuspending-sample)

[7. Uncoded Villages](https://github.com/OpenCHS/jss-sickle-cell-screening/wiki/Home/#7-uncoaded-villages)

### 1. Count of all ANC/Non-ANC:

**Title of the Report on Metabase :** [Count all ANC/Non-ANC](https://reporting.openchs.org/question/299)

**Purpose of the Report:**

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

**Purpose of the Report:**

**Criteria / Logic for data:** In this report all the individuals in the system will be there in the list.

**Columns (along with logic for columns except the basic ones):**

|Columns| Description |
|-------|-------------|
|Name | Name of beneficiary register in the system |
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
Exited | The status of an individual in the program whether exited or not form the program.

**Filter:** These are the following filters that user can use to see the specific data: 
             
Village, Block, Name, Enrollment Number. 

### 3. Relative Screening Report:

**Title / Metabase Question name:** [Relative Screening Report](https://reporting.openchs.org/question/242)

**Context / Purpose of the report:** The user wants to see the list of all relatives of the women who have got trait (AS) or sickle cell disease (SS/Beta Thal/Other)

**Criteria / Logic for data:**  Show all the registered relative for the ANC who detected as sickle cell positive.

**Columns (along with logic for columns except the basic ones):**

| Columns | Description |
|---------|-------------|
| Name | Name of Pregnant Woman
DOB | DOB of Pregnant Woman
Gender | Female by default
Husband/Father Name | Name of Husband or Father of Pregnant Woman
Block | Block/Taluka of Pregnant Woman 
Village | Village of Pregnant Woman
Address | Complete address of Pregnant Woman
Registration Date | Date when pregnant woman got registered in the system
Phone Number |  Contact number of Pregnant woman
Genotype of PW | HB genotype of Pregnant woman (Options - AS,SS,Beta Thal or Other)
Relative Name | Name of relative registered of the pregnant woman in the system
Relation | Relation between Pregnant woman and the relative
Relative Block | Block/Taluka of Relative
Relative Village | Village of Relative
Relative Phone Number |  Contact number of Relative
Relative Reg Date | Date when relative got registered in the system
Screened | Yes if enrolment done, No if enrolment not done

Filters: Genotype of PW, Block, Village(of Women), Genotype of Relative

### 4. New Enrolment(screened) Vs Diseased

**Title / Metabase Question name:** [New Enrolment(Screened) Vs Diseased](https://reporting.openchs.org/question/220)

**Context / Purpose of the report:** The client needs the report of new screened cases each month and each week and out of these how many are the sickle cell positive.

**Criteria / Logic for data:**
Definition of Positive –  Trait and Sickle cell disease (AS, SS, Beta Thal and Other by HPLC test)
Definition of No of new Screenings – All enrolled people
We need the Villages where enrolment is 0 for that time period.

**Columns (along with logic for columns except the basic ones):**

| Columns | Description |
|---------|-------------|
| Block | 
| Village | 
| No of new Screenings | 
| Positive Cases | 
| ANC Screened | 
| Non-ANC Screened | 

### 5. Report for Users

**Title / Metabase Question name:** [Report for Users](https://reporting.openchs.org/question/300)

**Context / Purpose of the report:**

**Criteria / Logic for data:**

**Columns (along with logic for columns except the basic ones):**

|Columns | Description|
|--------|------------|
|ANM Name
|Total Sample (Individual)
|ANC
|ANC +ve
|Non ANC
|Non ANC +ve
|Due ANC(Registered but not screened)
|AS
|AA
|SS
|Beta thal
|Others

**Filters:** Date Range (on Date of Registration) 

### 6. Sample Status(Pending Sample)

**Title / Metabase Question name:** [Sample Status (Pending Sample)](https://reporting.openchs.org/question/300)

**Context / Purpose of the report:** User wants to track the sample collected by HW. Based on the result of the sample user will know whether the screening is done for that sample or any step is still pending.

**Criteria / Logic for data:** Show all the cases that are in process of screening or screened.

**Columns (along with logic for columns except the basic ones):**

|Columns | Description |
|--------|-------------|
|Name | 
DOB | 
Gender | 
Husband/Father Name | 
Block | 
Village | 
Address | 
Registration Date | 
Phone Number  | 
Sample Number | 
Date of collection  | 
Name of Lab| 
Date of send to lab | 
Solubility result | 
Electrophoresis result | 
HPLC Result | 
ANC/Non-ANC |

Filters: Name of the lab, ANC/Non-ANC, Based on sample pending for the type of test (eg. – Solubility, electrophoresis, HPLC), Date of collection (Date range).

### 7. Uncoaded Villages

**Title / Metabase Question name:** [Uncoded Village](https://reporting.openchs.org/question/250)

**Context / Purpose of the report:** The implementation doesn’t have a complete list of all the villages so we have put a village called ‘Other’. Once this is selected a question appears in registration form which asks for ‘Other village name’. The coordinators will keep reviewing these free text fields and keep on asking us to added coded list of villages. 

**Criteria / Logic for data:**

**Columns (along with logic for columns except the basic ones):**

|Columns | Description |
|--------|-------------|
Other Village name | 
Block name | 
District name | 
Individual name | 
Registration date

**Filters:** Date filter on registration date