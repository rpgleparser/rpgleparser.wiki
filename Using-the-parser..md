    import org.antlr.v4.runtime.ANTLRInputStream;
    import org.rpgleparser.RpgLexer;
    import org.antlr.v4.runtime.TokenStream;
    import org.rpgleparser.RpgParser;
    
    final ANTLRInputStream input = new ANTLRInputStream(inputString);
    final RpgLexer lexer = new RpgLexer(input);
    final TokenStream tokens = new CommonTokenStream(lexer);
    final RpgParser parser = new RpgParser(tokens);
    final RpgParser.RContext parseTree = parser.r();

Extend org.rpgleparser.RpgParserVisitor<T> to create a visitor

    visitor.visit(parseTree);