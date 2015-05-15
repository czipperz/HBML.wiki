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

------------------------------

Another one of these shortcuts is the `@`. It provides a shortcut for `%a(href=$LINK_HREF)`.
These lines are equivalent:

    <a href="http://google.com">Google</a>
    %a(href="http://google.com") Google
    @"http://google.com" Google