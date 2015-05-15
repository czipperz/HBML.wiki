Divs are used constantly enough that we can just write a `.` or `#` to represent a class or id, respectively, following CSS.

    #wrapper {    <!-- Generates <div id="wrapper"> -->
    }             <!--           </div>             -->

Note: This syntax can also be used to describe other blocks.

------------------------

Since Divs don't use a `%div` all the time, it may look confusing to see this:

    %ul#menu {               <!-- Generates <ul id="menu">         -->
        %li First Element    <!--           <li>First Element</li> -->
        <!-- ... -->
    }                        <!--           </ul>                  -->

Well what if we actually wanted to generate `<ul><div id="menu">`? Just use a blank `%` to indicate this. This `%` works anywhere to mark an empty div. HBML is smart enough to automatically close it as well!

    %ul%#menu {              <!-- Generates <ul><div id="menu">    -->
        %li First Element    <!--           <li>First Element</li> -->
        <!-- ... -->
    }                        <!--           </div></ul>            -->