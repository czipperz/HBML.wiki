Lets look at some basic tag usage in HTML:

    <!--HTML Style-->
    <head>
        <title>Basic Website</title>
    </head>

HBML uses a percent before the block name (`%block-name`). Use curly brackets to specify the contents of the block. This is how we would rewrite the above HTML code:

    <!--HBML Style-->
    %head {
        %title Basic Website
    }

This is a lot prettier and allows for you to choose how to indent things. This is also valid:

    %head {
    %title Basic Website
    }

However this is **not valid**:

    %head { %title Basic Website }