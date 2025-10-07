# How User Will Use it
## Installation
```
git clone https://github.com/shamahoque/nlp-sentence-match.git
```
```
cd nlp-sentence-match
```
```
npm install
```
1. create `.env.local` file in root directory
2. Inside the .env.local file use your `OPENAI_API_KEY=`*************** (paste your api key here)
3. **Download** and **Install** `MongoDB` from [MongoDB_Download](https://www.mongodb.com/try/download/community)
```
npm run dev
```
Your server will start and browse for `localhost:3000` in your browser.
## Level & Scene Manager
There are two inputs `Level_Name` and `Scene_Name` with a
`Add` button. When you click on `Add` button after giving level and scene name the level and scene are listed with a `open` button in a table list.
After clicking open button new UI will load.
## Sentence Generation
In new UI you can see a input text box and a generate button to generate similar sentences. Inside the text box you have to type sentence what you want then click on `Generate` button.
## Edit Sentence
There are list of generated sentence will show in the sentence collection area, where you can edit and remove sentences according to your requirements.
When you click on `Edit` button a popup will appear where you can edit text and after editing can click on `Save Changes` button to make changes or `Cancel` to discard changes.
## Remove Sentnece
When you click on remove button , the sentence immediately delete from the list and you cannot undo it. So, be careful to remove sentence.
## Model Training
After all set, you can train the model by clicking `Train Model` button. It will train the model. If you using your existing session then `update` button will appear you have to click on that button.
### Training Existing sentence
If you create sentences and exit or go back from the site, after coming back it will automatically fetch your previous sentences and you can train them with further modification. Or you can just test the model by giving sentences.
## Test/Match Sentences
### Adding Test Sentences
After training completion, you can enter sample sentence and click on `Add` button to add the sample sentence to the list. Thus you can test the model with multiple sentences.
### Editing Test Sentences
Also here, you can edit sentence. When you click on `Edit` button, don't think it get removed but it will appear in textBox from where you can edit and add it to the list.
### Locate Generated Trained Model
When you click on `Match Collected Sentence` button, after calculating, it will show **Overall_Score** in `Test Results:`. There will create a JSON embedding file for this test. If you test it further and accuracy won't be improved then no change will happen both in database and generated file. But , if accuracy get improved, then JSON will be replaced with current accuracy and the mondgodb database will also be updated with better accuracy result. As the model name the generated best accuracy JSON file path will save in database