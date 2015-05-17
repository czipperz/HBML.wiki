Lets look at some basic tag usage in HTML:

    <!--HTML Style-->
    <head>
        <title>Basic Website</title>
    </head>

HBML uses a percent before the block name (`%block-name`). Use curly brackets to specify the contents of the block. This is how we would rewrite the above HTML code:

    <!--HBML Style-->
    %head {                    <!-- <head>                       -->
        %title Basic Website   <!-- <title>Basic Website</title> -->
    }                          <!-- </head>                      -->

This is a lot prettier and allows for you to choose how to indent things. This is also valid:

    %head {                    <!-- <head>                       -->
    %title Basic Website       <!-- <title>Basic Website</title> -->
    }                          <!-- </head>                      -->

However this doesn't work as expected because HBML **DOES NOT** PARSE TEXT AFTER THE FIRST CHARACTER:

    %head { %title Basic Website }  <!-- <head><title>Basic Website }</title> -->