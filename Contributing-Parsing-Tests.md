# Adding parsing tests
1.  Add an RPGLE source file to /rpgleparser/src/test/resources/org/rpgleparser/tests or one of its subfolders.  The file should have an .rgple extension.
1.  Run the Junit test org.rpgleparser.integration.TestFiles
1.  The test will automatically generate a file ending in .expected.txt
  1. The expected file will contain a formatted printout of the tokens
  1.  , and a formatted printout of the parse tree.
1.  The expected file will be used to validate future executions of the test. 

## Example expected file
		/*===TOKENS===*/
		CS_FIXED                 <C>
		BlankIndicator           <  >
		BlankFlag                < >
		BlankIndicator           <  >
		CS_BlankFactor           <              >
		OP_BEGSR                 <BEGSR>
		CS_FactorContent         <SUBRT1>
		CS_BlankFactor           <              >
		CS_FieldLength           <     >
		CS_DecimalPositions      <  >
		BlankIndicator           <  >
		BlankIndicator           <  >
		BlankIndicator           <  >
		EOL                      <
		>
		CS_FIXED                 <C>
		BlankIndicator           <  >
		BlankFlag                < >
		BlankIndicator           <  >
		CS_BlankFactor           <              >
		OP_ENDSR                 <ENDSR>
		CS_FactorContent         <SUBRT1>
		CS_BlankFactor           <              >
		CS_FieldLength           <     >
		CS_DecimalPositions      <  >
		BlankIndicator           <  >
		BlankIndicator           <  >
		BlankIndicator           <  >
		EOL                      <
		>
		/*===TREE===*/
		(r
		  (cspec_fixed
		    C
		    (cs_controlLevel '  ')
		    (onOffIndicatorsFlag ' ')
		    (cs_indicators '  ')
		    (factor '              ')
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
		  )
		  (cspec_fixed
		    C
		    (cs_controlLevel '  ')
		    (onOffIndicatorsFlag ' ')
		    (cs_indicators '  ')
		    (factor '              ')
		    (cspec_fixed_standard
		      (csENDSR
		        ENDSR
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
		  )
		)
		/*======*/