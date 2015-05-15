To use properties, put them inside of parenthesis:

    %ul(id="menu") {      <!-- Generates <ul id="menu">      -->
        %li First Item    <!--           <li>First Item</li> -->
        <!-- ... -->      <!--           ...                 -->
    }                     <!--           </ul>               -->

IDs and Classes are so common that we can just refer to them as `#` and `.`, following CSS:

    %ul#menu.colorz.awesome {        <!-- <ul id="menu" class="colorz awesome">  -->
        %li.not-a-link First Item    <!-- <li class="not-a-link">First Item</li> -->
        <!-- ... -->                 <!-- ...                                    -->
    }                                <!-- </ul>                                  -->