## USED AI Tools

1. Claude-code


## Where and how AI Tools were used

* I used claude code for each section for generating the code.
* For each section I promt claude code to what to do in each section (each cell).
* Brainstroming tasks - Used claude code for getting ideas for how the predictive modeling in modern factories are done, How to handle bussinus logic perfectly and best flow for the project.

## Two or three important prompts or conversations

prompt 01 - `"Claude think as a manager of a textile wet-processing factory" group me most critical concerns for delay production order and explain me the importance of the businuss logic if I build a machine learning solution to predic whether a production order is likely to be delayed."`

prompt 02 - `"Claude use previously splited data sets(X_train and y_train sets) and use HistGradientBoostingClassifier, RandomForestClassifier, DecisionTreeClassifier and Logistic Regression for 5-fold stratified cross-validation and print cross validate results also. And write a srcipt to select best model and fit the model with the best model."`

prompt 03 - `"Claude write a script to calculate the Delay rate by machine_utilization_pct and delay rate by queue_length as a table. The script should print first Delay rate by machine_utilization_pct followed by macine_utilization_pct, delay_rate and n (numeber of delay orders for the machine_utilization_pct) and same way for the delay rate by queue_length"`




## Examples of AI suggestions I accepted

1.  Handle the categorial data and add it to a onehotencoding 
2.  Instead of droupping entire row for missing values, use data imputation methods.
3.  Check the correlation of Categorial data with chi-squre and CramersV methods.


## Examples of AI suggestions I rejected or corrected

1. In the first place Claude went for implementing a Pytorch. I have rejected it.
2. In the model eveluvation section, claude only do it for cross validation for five times. Then I want to check the cross validate it repeatedly. Then I corrected it.
3. In the feature distrubution(Numerical values), claude it done for both delayed and ontime sperately in one graph. I wanted to see how the distribition is like without delay and ontime. Then I recorrected that code to plot it again without separation of delayed and ontime. (To verify the distribution for data imputation task to decide use median).

## Errors or limitations I identified

1. Claude make silent Decision making without any inform.
2. Discussion before implementation - One time I have encounterd, Calude implemented unnessary codeblocks without a discussion.


## Important decisions made by I rather than the AI

1. Feature Engineering step for the dataset.
2. Test for 5-fold stratified cross-validation to conform the best model.
3. Data visulisation for imputations.
4. Identify the limitation of the dataset.
5. Identify the  Additional data field.
6. Give suggestions for the production planner without overwhelming them with alerts.


## How verified AI-generated code and results

I went every section for chechking for the logic correctness.