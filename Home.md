[API Documentation](https://github.com/clever--code/iQuery/wiki/API-Documentation)

<br/>
> What is jQuery?

iQuery is a JavaScript library fast, small and rich in resources, based on jQuery, however using the native capabilities of the browser. He does things like HTML document transverse and manipulation, event handling and Ajax much simpler with a gallery of the identical functions offered by jQuery, however this in turn does not work in IE, only in modern browsers like Firefox and Google Chrome.

<br/>
> How to use

Use date symbol informing the operator, eg $ operator that is used by jQuery <br/>
`<script data-symbol="$" src="iQuery.js"></script>` <br/>
The default operator is the $i or iQuery. If you want to use $ as the default in jQuery, do not forget to inform the data-symbol.

<br/>
> A Brief Look

DOM Traversal and Manipulation <br/>
`1 | $( "button.continue" ).html( "Next Step..." )`

<br/><br/>
> Event Handling

Show the #banner-message element that is hidden with display:none in its CSS when any button in #button-container is clicked.
`1 | var hiddenBox = $( "#banner-message" );` <br/>
`2 | $( "#button-container button" ).click( function( event ) {` <br/>
`3 | hiddenBox.show();` <br/>
`4 | });`


<br/>
> Ajax

Call a local script on the server /api/getWeather with the query parameter zipcode=97201 and replace the element #weather-temp's html with the returned text.

`1 | $.ajax({` <br/>
`2 |   url: "/api/getWeather",` <br/>
`3 |   data: {` <br/>
`4 |     zipcode: 97201` <br/>
`5 |   },` <br/>
`6 |   success: function( data ) {` <br/>
`7 |     $( "#weather-temp" ).html( "<strong>" + data + "</strong> degrees" );` <br/>
`8 |   }` <br/>
`9 | });` <br/>