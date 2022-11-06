# Design&Planning
Rev. 1.1 2022-11-06 - minor fix



## System Architecture

<img width="452" alt="image" src="https://user-images.githubusercontent.com/49906112/199463235-e449d9a6-afe4-4655-9bcc-6fe42c1476eb.png">

* Frontend
    * React 
* Backend 
    * Django 
        * main app: letter writing api
        * gift app: gift api
* AI Server 
    * 초반: Kakao KoGPT API
    * 후반: BentoML + Pytorc
 
## View

<img width="452" alt="image" src="https://user-images.githubusercontent.com/49906112/199464065-88cd59cb-3130-45dd-9504-78a16cf7363d.png">


***

## Functionality and Requirements are described as below.
 
 
 
### 1. Index Page

- Landing page

- Show D-day for occasion like Valentine, Christmas ,etc

- Button to create Letter page



### 2.Create Letter Page

 - Create a Letter

 - Input fields( name, occasion, style, …) 

 - Pressing create button will send request to Django backend 

 - After creation show button to gift recommendation page or decorate letter page
 
 
### 3. Gift Recommendation Page
- Can choose price, gender, occasion

- Pressing recommendation button wil send request to backend

- Show list of recommended gift and clicking it will lead to naver smart store

### 4. Decorate Letter Page

- Get created letter as props from create letter page

- Can choose backgrounds and fonts

- Pressing recommendation button will show up pdf with given backgrounds and fonts

- User can download it with download button


# Design Details

## Frontend

![image](https://user-images.githubusercontent.com/86117225/200153619-0d661c82-77a0-4ad0-a4c3-a5ad55978423.png)


1.1 Index

-main page of our view
-show d-dates til couple’s holiday.
onCreateClick(): route to create Letter/////

1.2 calender

-highlight the date today and upcoming holiday

1.3 create Letter

- onCreateClick: send request(POST/generate_letter) to the backend.and untul api call returns created letter show circular progress

- onParameterChange: setnewstate to parameters when input changes

- onDecorateClick: route to decorate Letter

- onGiftClick: routr to gift Recommendation



1.4 decorate Letter

- createPreview : return component preview with given fonts and backgrounds

- onFontsChange= set new state to fonts and call createPreview to rerender

- onBackgroundsChange= set new state to backgrounds and call createPreview to rerender

- onDownloadClick= download current image to pdf

1.5 preview

- render image of letters with given fonts and background

1.6 gift Recommendation

- getRecommend: : send request(POST/gift) to the backend. And decode json response so it can create and initialize gift 


1.7 gift-recomment-list : a components with list of component gift

1.8 gift : a component with gift infos



## 2.Backend & AI Server

1. Main.app
letter writing API 
- POST /generate-letter 
 - letter_type (string): Type of letter (ex: anniversary)
 - emotion (string): What emotion to convey.
 - tone (string): Tone of voice
 - example (string): User supplied text for generation
For each options, hyperparameter and prompt engineering will be done, and AI Server will be called.




2. Gift.app
gift API 
- GET /gift 
 - price(int): price range of the gift. 0 for the below 10,000 won, 1 for the 10,000~30,000 won …
 - gender(int): gender of whom present for. 0 for man and 1 for woman


3. AI server

Using KoGPT API for prototype 
- https://developers.kakao.com/docs/latest/ko/kogpt/rest-api
- POST v1/inference/kogpt/generation 
 - prompt (string): The prompt for generation
 - max_tokens (int): Maximum number of tokens to generate
 - temperature and top_p value will be set after experimentation

Using our AI server (Bentoml) 
- POST /generate 
 - prompt (string): The prompt for generation
 - max_tokens (int): Maximum number of tokens to generate
 - Other hyperparameters will be exposed after experimentation
