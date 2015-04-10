    import org.antlr.v4.runtime.ANTLRInputStream;
    import org.rpgleparser.RpgLexer;
    import org.antlr.v4.runtime.TokenStream;
    import org.rpgleparser.RpgParser;
    import org.rpgleparser.utils.FixedWidthBufferedReader.FixedWidthBufferedReader(PushbackReader)
    
    final ANTLRInputStream input = new ANTLRInputStream(inputString);
    // OR use the following to ensure each line has at least 100 characters in it.
    // final ANTLRInputStream input = new ANTLRInputStream(new FixedWidthBufferedReader(inputString));
    final RpgLexer lexer = new RpgLexer(input);
    final TokenStream tokens = new CommonTokenStream(lexer);
    final RpgParser parser = new RpgParser(tokens);
    final RpgParser.RContext parseTree = parser.r();

Extend org.rpgleparser.RpgParserVisitor<T> to create a visitor

    visitor.visit(parseTree);