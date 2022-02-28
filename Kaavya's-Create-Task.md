**Idea: Art Gallery Location Finder**
Description: Art Gallery Location Finder with a Google Map embedded to scroll/zoom to find art gallery locations. Also includes a search bar with the top favorite galleries in San Diego and Los Angeles and searching them links to a google map location. 

**Final Committed Code**

https://github.com/Tyler929/WalkieTalkies/commit/ebc024556a898c51200332e8ceb49a9b1d03e7c2 

https://github.com/Tyler929/WalkieTalkies/commit/c1d755504f4628d3b791d661447f87a0667fa13d

**Written Responses:**

3ai:

The purpose of my program is to pull google map data from a list using a search bar to allow users to search for art gallery locations. My program also provides a general google map for users to scroll through to search for other art gallery locations.

ii:

In my video, the user scrolls and zooms through the general google map. The user hen goes to the search bar to search for some of the more popular art galleries in San Diego and Los Angeles. After searching for the name of an art gallery and clicking on it, the user is directed to the google map location for the searched art gallery. 

iii:

In my video, the input is the user searching for the name of the art gallery. The output is the redirection to a google map of the searched art gallery location when the user clicks on name of the gallery searched. 

3bi:

<ul id="UL">
        <li><a href="https://www.google.com/maps/place/The+San+Diego+Museum+of+Art/@32.7321625,-117.1526187,17z/data=!3m2!4b1!5s0x80d954bdf028569f:0x1b564b9b18b59a80!4m5!3m4!1s0x80d954bdeb25222f:0x792fd3a3e7d60310!8m2!3d32.732158!4d-117.15043">San Diego Musuem of Art</a></li>
        <li><a href="https://www.google.com/maps/place/Museum+of+Contemporary+Art+San+Diego+-+Downtown/@32.7172333,-117.2394517,12z/data=!4m9!1m2!2m1!1smuseum+of+contemporary+art+san+diego!3m5!1s0x80d954abc97935a7:0x8d54cc3fb383c198!8m2!3d32.7171923!4d-117.1693841!15sCiRtdXNldW0gb2YgY29udGVtcG9yYXJ5IGFydCBzYW4gZGllZ28iA4gBAZIBCmFydF9tdXNldW0">Museum of Contemporary Art San Digeo</a></li>
        <li><a href="https://www.google.com/maps/place/Los+Angeles+County+Museum+of+Art/@34.0639367,-118.361418,17z/data=!3m1!4b1!4m5!3m4!1s0x80c2b93cca9c7ab1:0x9b191d3aac3e37!8m2!3d34.0639323!4d-118.3592293">Los Angeles County Museum of Art</a></li>
        <li><a href="https://www.google.com/maps/place/The+Getty/@34.0780402,-118.4762841,17z/data=!3m1!4b1!4m5!3m4!1s0x80c2bcd74227366f:0xda784a5a15aaaa25!8m2!3d34.0780358!4d-118.4740954">The Getty</a></li>
    </ul>

ii:

 input = document.getElementById("Input");
            filter = input.value.toUpperCase();
            ul = document.getElementById("UL");
            li = ul.getElementsByTagName("li");
            for (i = 0; i < li.length; i++) {
                a = li[i].getElementsByTagName("a")[0];
                txtValue = a.textContent || a.innerText;
                if (txtValue.toUpperCase().indexOf(filter) > -1) {
                    li[i].style.display = "";
                } else {
                    li[i].style.display = "none";
                }

iii:

li

iv:

The data contained in my list represents the google map locations of the top favorite art galleries in San Diego and Los Angeles.

v:

The selected list manages complexity in my program by ordering the google maps in the order of the dropdown. If I did not use this list, then there would be no way to store the search options for the favorite art galleries.

3ci:

<script>
        function searchlocation() {
            var input, filter, ul, li, a, i, txtValue;
            input = document.getElementById("Input");
            filter = input.value.toUpperCase();
            ul = document.getElementById("UL");
            li = ul.getElementsByTagName("li");
            for (i = 0; i < li.length; i++) {
                a = li[i].getElementsByTagName("a")[0];
                txtValue = a.textContent || a.innerText;
                if (txtValue.toUpperCase().indexOf(filter) > -1) {
                    li[i].style.display = "";
                } else {
                    li[i].style.display = "none";
                }
            }
        }

    </script>

ii:

<input type="text" id="Input" onkeyup="searchlocation()" placeholder="Search for top gallery locations.." title="find gallery">

iii:

The procedure contributes to the search function of the program because it filters through the search list in order to search for an art gallery.

iv:

The user types an art gallery into the search bar and the function filters out the searches to try to find what the user is searching for. 

3di: 

The first call is when the user searches for the name of the art gallery. This call filters the search for the gallery. The second call is when the user clicks on the searched name. This call redirects the user to the google map location of the art gallery.

ii:

Condition for first call: If the user types in to the search bar, then program will filter the search results.

Condition for the second call: If the user clicks on the search result, then the program will redirect to the google map of the search.

iii:

Result of first call: The result of the first call is filtering the search options.

Result of the second call: The result of the second call is redirecting to the google map. 

**Video** 



  

https://user-images.githubusercontent.com/35751349/155950383-ae6f89ba-f608-4d3a-b26f-207fb5b44756.mp4













