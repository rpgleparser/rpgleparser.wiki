
The standard ANTLR4 toStringTree prints the tree out in lisp(ish) format in one long string with no line breaks.  The following code prints the tree a very similar format with the following differences:

1. blank literals are quoted.   

        (rule '      ')
          instead of 
        (rule       )
2. Any sub trees that would render in a line over 80 long are split.

#### Example Code
        import org.rpgleparser.utils.TreeUtils;
        //...
        ParseTree tree;
        RpgParser parser;
        //...
        String treeString = TreeUtils.printTree(tree, parser);
        System.out.println(treeString);

#### Example output
		    (cspec_fixed_standard
		      (csBEGSR
		        BEGSR
		        (cspec_fixed_standard_parts
		          (factor (factorContent SUBRT1))
		          (resultType '              ')
		          '     '
		          '  '
		          (resultIndicator '  ')
		          (resultIndicator '  ')
		          (resultIndicator '  ')
		          \r\n
		        )
		      )
		    )
