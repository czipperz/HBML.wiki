If you want to escape some text, you can do it in two ways. For a single line to be escaped, use `\-`:

    \- #maddox    <!-- #maddox                  -->
    #maddox       <!-- <div id="maddox"> </div> -->

Make a larger amount of lines to be escaped use `###` *on their own line* before and after the text to be unparsed:

    ###
    public class asdf {
        public static void main(String[] args) {
            System.out.println("YEA");
        }
    }       <!-- Closing brackets are not parsed because the text is escaped -->
    ###

If you put a single word after the `###`, it will require the closing `###` to also end with that word.

    ###Outer
    public class asdf {
        public static void main(String[] args) {
            System.out.println("YEA");
        }
    }       <!-- Closing brackets are not parsed because the text is escaped -->
    ###     <!-- still puts `###` -->
    ###Outer