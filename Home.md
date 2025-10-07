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
create `.env.local` file in root directory
Inside the .env.local file use your `OPENAI_API_KEY=`*************** (paste your api key here)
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
After all set you can train the model by clicking `Train Model` button.
### Training Existing sentence
## Test/Match Sentences
## Adding Test Sentences
## Editing Test Sentences
## Locate Generated Trained Model
## See Data In MongoDB