Welcome to the tree-sitter-MEDFORD wiki!
I will be using this more to document my trials and errors. 

There is an issue that I need to manually change the "#define LANGUAGE_VERSION 13" from 14 to 13 to appease the tree-sitter-cli or tree-sitter-python. I also needed to change #include <tree_sitter/parser.h> to #include "tree_sitter/parser.h" to have it see the .h file. 

I included a -I./src for the gcc command which is needed for the above  #include <tree_sitter/parser.h> instead #include "tree_sitter/parser.h"

I have manually generated python files. Although I feel it should automatically do it. I wanted to try to mimic https://github.com/WhatsApp/tree-sitter-erlang/tree/main but I didn't know how to use the python files so I just fell back to the files which I had working. 

I also have updated the sample to output the tree with the text. 