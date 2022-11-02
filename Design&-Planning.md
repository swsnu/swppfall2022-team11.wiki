**#Design&Planning**
Rev. 1.0 2022-10-23 - initial version

***

**System Architecture**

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
 
#View****

<img width="452" alt="image" src="https://user-images.githubusercontent.com/49906112/199464065-88cd59cb-3130-45dd-9504-78a16cf7363d.png">


***

##Functionality and Requirements are described as below.
 
 
 
1. Index Page

       * Landing page
       * Show D-day for occasion like Valentine, Christmas ,etc
       * Button to create Letter page



2.Create Letter Page

 *Create a Letter
 *Input fields( name, occasion, style, …) 
 *Pressing create button will send request to Django backend 
 *After creation show button to gift recommendation page or decorate letter page
 
 
3.  Gift Recommendation Page
-       Can choose price, gender, occasion
-       Pressing recommendation button wil send request to backend
-       Show list of recommended gift and clicking it will lead to naver smart store.

4.     Decorate Letter Page
-       Get created letter as props from create letter page
-       Can choose backgrounds and fonts
-       Pressing recommendation button will show up pdf with given backgrounds and fonts
-       User can download it with download button

***

# Design Details


