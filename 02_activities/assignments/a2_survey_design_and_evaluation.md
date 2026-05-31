# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `#`

Describe the purpose of your survey:
```
Scenario 1:
The purpose of the survey is to understand why there is a high turnover of employees occupying entry- and lower-level positions in the tech company. To do so, a stratified sample of employees occupying entry- and lower-level positions will be collected to answer a questionnaire about their job satisfaction. More specifically, a random sample of employees will be collected within each department, which represent the stratum. To identify which issues might cause the turnover, questions are asked about their level of satisfacton towards their supervisor, co-workers and tasks/responsibilities within the company.

```

Describe your target population, sampling frame, sampling units, and observational units:
```
The target population are the employees of the tech company who are occupying entry- and lower-level positions. The sampling frame are randomly sampled employees of the tech company who occupy entry- and lower-level positions who received an email asking them to answer the questionnaire anonymously. The sampling units are each employee who received the email and the observational units are the ones who completed it.
```

Your 5-10 question survey:
```
1. How long have you been working for this company? 1. less than a year, 2. 1 to 3 years, 3. More than 3 years
2. In which department are you working?
3. Overall, how satisfied are you with your job? 1. Not at all satisfied to 7. Really satisfied
4. How would you describe your relationship with your supervisor? 1. Not at all satisfying to 7. Really satisfying
5. Do you feel supported by your supervisor? 1. Not at all to 7. A lot
6. How would you describe your relationship with your co-workers? 1. Not at all satisfying to 7. Really satisfying
7. Are you satisfied with the tasks and responisbilities assigned to you in the context of your job? 1. Not at all satisfied to 7. Really satisfied
8. What changes could be implemented in your department to improve your workplace satisfaction. Please write your thoughts below.

```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1. Sample type: Stratified sampling, with the strata being geographic areas. Within each stratum, they selected a random sample without replacement.
2. Sample size: 16,149
3. Target population: All individuals above 15 years old in Canada (excluding residents of the Yukon, Northwest Territories, and Nunavut and full-time residents of institutions).
4. Sampling frame: Individuals above 15 years old living in Canada whose residence is listed on the "Adress Register" or/and whose telephone number was available to Statistics Canada.
5. Survey mode(s): Electronic questionnaire or telephone interview.
6. Timeline: September 4th to December 28th, 2018.
7. Response rate: 41.9%
8. Weights: Weights were included to adjust for households having a greater probability to be selected in the sample and to represent non-responding telephone numbers. They also included a "person weight" to account for the number of persons living in each household. This "person weight" was then adjusted to reflect the population counts within each stratum, as well as income and age-sex population distributions within each province. 
9. Data processing: The data was captured through an electronic survey completed by participants themselves or interviewers. The answers to open-ended questions were coded into categories, the responses related to topics such as occupation, language and religion used standard classification systems used in other surveys, and the coding of responses pertaining to organizations followed the International Classification of Nonprofit Organizations (ICNPO). Some items and variables were combined to create new variables for data analysis.
10. Cleaning, imputation, etc: Duplicates, complete non-responses and out-of-scope responses were removed from the dataset. Some of the missing and incorrect responses were imputed or corrected deterministically, others were coded as "Not stated" or "Valid Skip".
11. Source of error: Non-responses were an important source of non-sampling errors. Other sources of non-sampling errors were: "Interviewers may misunderstand instructions, respondents may make errors in answering questions, the answers maybe incorrectly entered into the EQ system, and errors may be introduced in the processing and tabulation of the data". Sampling error was estimated using the coefficient of variation (CV).
12. Limitations, known biases, etc: The non-responses represent a limitation as there might be a selection bias here. The people who refused to answer the survey probably differed than those who were willing to. This could be an issue since the survey is a about giving and volunteering. The people who answered the survey might be more generous and willing to help than those who did not. Thus, the sample might not accurately reflect the target population and introduce biased estimates.
13. Link to documentation and any additional sources used: I used the pdf found on this webpage (in the folder "guide"): https://www150.statcan.gc.ca/n1/pub/45-25-0001/cat5/c33_2018.zip 
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 09 February 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
