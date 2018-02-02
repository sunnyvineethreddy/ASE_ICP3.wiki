                                     !!!!Advance Software Engineering ICP 3!!!!

Name: Vineeth Reddy Kottam

Class Id: 15

LabId: 7-1

Mail-id: vkpcw@mail.umkc.edu

Professor: Yug Yung Lee

Source code:

Step: 1 Creating a text box to enter the food item and a button to display the calorie and weight details on click.

`<input type="text" id="myItem" ng-model="fooditem" placeholder="Enter food">`

`<button href="" id="myButton" ng-click="getTotalNutrition()">Submit</button>`

`<div class="NutritionDetails"><p ng-bind-html-unsafe="caloriesandweight.html"></p><p ng-bind-html-unsafe="caloriesandweightaudio.html"></p></div>`

Step: 2 Linking EDAMAM's and watson's text to speech API's to show the calorie and weight details on entered food item.

`var total =  recipe + " has " + itemcalories + " and weights" + weight + "grams";
                        $scope.caloriesandweight = {
                            html: " Contains " + itemcalories + "calories </br>" + "weight is " + weight
                        }
                        $scope.caloriesandweightaudio = {
                            html: "<a href=\"https://stream.watsonplatform.net/text-to-speech/api/v1/synthesize?username=6b64353e-9897-453c-8f62-2418a46270a7&password=4Ndc7b8REIKF&text="+total+"\">Click Here</a>"
                        }`

Step: 3 Adding styles to the display grid.

`<style>
        .NutritionDetails {
            height: 150px;
            width: 250px;
            border: 1px dashed #ccc;
            padding: 1em;
        }
    </style>`

Displaying Nutrition Details using EDAMAM's API:

On entering the "1 watermelon" and on click of submit it is able to display to Calories and Weight details of 1 Water Melon.

![](https://github.com/sunnyvineethreddy/ASE_ICP3/blob/master/Documentation/Nutrition%20web%20page%20with%20data.png)

Text to speech conversion using Watson Text to Speech API:

![](https://github.com/sunnyvineethreddy/ASE_ICP3/blob/master/Documentation/Text%20to%20speech.png)


References:

[1]. https://www.edamam.com/

[2]. https://www.ibm.com/watson/services/text-to-speech/

Technical partner GitHub Link: https://github.com/vp5dt/ICP_Assignment/tree/master/ICP3

Technical partner WIKI Link: https://github.com/vp5dt/ICP_Assignment/wiki/Nutrition-ICP



