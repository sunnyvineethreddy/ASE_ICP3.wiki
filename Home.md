                                     !!!!Advance Software Engineering ICP 3!!!!

Name: Vineeth Reddy Kottam

Class Id: 15

LabId: 7-1

Mail-id: vkpcw@mail.umkc.edu

Professor: Yung Yung Lee

Source code:

Step: 1 Creating a text box to enter the food item and a button to display the calorie and weight details on click.

`<div class="myNutritionData" align="center">
    <div ng-app="totalNutrition" ng-controller="totalNutritionCtrl">
        <h1>Today's Calorie Intake</h1>
        Enter food item: <input type="text" id="myItem" ng-model="fooditem" placeholder="Enter food">
        <br/>
        <br/>
        <button href="" id="myButton" ng-click="getTotalNutrition()">Submit</button>
        <br/>
        <br/>
        <div class="NutritionDetails">
            <p ng-bind-html-unsafe="caloriesandweight.html"></p>
            <p ng-bind-html-unsafe="caloriesandweightaudio.html"></p>
        </div>
    </div>
</div>`

Step: 2 Linking EDAMAM's and watson's text to speech API's to show the calorie and weight details on entered food item.

`<script>
        angular.module('totalNutrition', [])
            .controller('totalNutritionCtrl', function($scope, $http) {
                // Method to get the Calorie and weight details //
                $scope.getTotalNutrition = function() {
                    var recipe = $scope.fooditem;
                    $http.get('https://api.edamam.com/api/nutrition-data?app_id=39a5f5bf&app_key=3b435cd66dcfc463f07f73aeccd98d02&ingr=' + recipe ).success(function(data) {
                        console.log(data);
                        itemcalories = data.calories;
                        weight= data.totalWeight;

                        //Bringing all the data into a single variable

                        var total =  recipe + " has " + itemcalories + " and weights" + weight + "grams";
                        $scope.caloriesandweight = {
                            html: " Contains " + itemcalories + "calories </br>" + "weight is " + weight
                        }
                        $scope.caloriesandweightaudio = {
                            html: "<a href=\"https://stream.watsonplatform.net/text-to-speech/api/v1/synthesize?username=6b64353e-9897-453c-8f62-2418a46270a7&password=4Ndc7b8REIKF&text="+total+"\">Click Here</a>"
                        }
                    })
                }
            });
    </script>`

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


