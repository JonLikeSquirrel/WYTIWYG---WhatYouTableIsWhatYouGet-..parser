<b>
<span>
  <span>
  <span>
        //&nbsp;!&nbsp;WYTIWYG
  </span>
  <sup>What.You.Table.Is.What.You.Get</sup>
  </span>
  <br><span>//&nbsp;_&nbsp;impractically spec-tactical</span>
  <span>
</b>
<br>
<br>
... post it here later. **is like a 'wysiwyg' but one pass nested language parsing
<br>
  <br>


	.. this is the jist of it, need to fully document and also convert parts for c and JS so the 
	   same function wrappers in these four `_1,_2,_3,_4` can be pasted between c or js with never 
	   having to re-table anything ever

     _1. reserve enumerated table slot

     _2. when extentions are known, and which table to parse for those file extentions an array of tables can be used to pick the tbale that matches the extention

     _3. declare the tables to the enerated slot that was reserved

     _4. list the "parse jobs" or whatever with the commands to pick how the folder or file is handled or not handled when the parser runs the tables to make the token scope depth multi language nesting support flat easily traversable compact tape output


	//    | _1
	//    v
	// v RESERVE LANGUAGE ENUM TABLE SLOTS  ..but has a `RESERVED INDEX.. of -1` 
	// . to INDICATE when `NAE - NOTanENUM` or its `NULL.. when: NAO - NOTanOBJECT`
	// _{ <-START

	    // v IN JS INIT HERE.. TEST IF EXIST IN LOOK UP, ONLY INIT WHEN NOT, UPDATE INIT TO THROW AN ERROR IF MORE THEN ONCE, AND THEN ALLWAYS RETURN A STRING, JS NEEDS STRING AND C LANGUAGE NEEDS A LABEL FOR STRUCT ATTR
	    let gNuTmpREF_CREATE       =  undefined ;
	    const NU_NmNAO             =  gNuTmpREF_CREATE =  function(){  return xJC_aIEPTtqIDX_Ersvslot("NU_NmNAO"          ); } ;  gNuTmpREF_CREATE() ; // <-- these could do a LATE INIT, or on the spot, if whatever below.. later
	    const NU_NmPLACEBO         =  gNuTmpREF_CREATE =  function(){  return xJC_aIEPTtqIDX_Ersvslot("NU_NmPLACEBO"      ); } ;  gNuTmpREF_CREATE() ;
	    const NU_NmWebCSS          =  gNuTmpREF_CREATE =  function(){  return xJC_aIEPTtqIDX_Ersvslot("NU_NmWebCSS"       ); } ;  gNuTmpREF_CREATE() ;
	    const NU_NmWebHTML         =  gNuTmpREF_CREATE =  function(){  return xJC_aIEPTtqIDX_Ersvslot("NU_NmWebHTML"      ); } ;  gNuTmpREF_CREATE() ;
	    const NU_NmWebPHP          =  gNuTmpREF_CREATE =  function(){  return xJC_aIEPTtqIDX_Ersvslot("NU_NmWebPHP"       ); } ;  gNuTmpREF_CREATE() ;
	    const NU_NmWebJS           =  gNuTmpREF_CREATE =  function(){  return xJC_aIEPTtqIDX_Ersvslot("NU_NmWebJS"        ); } ;  gNuTmpREF_CREATE() ;
	    const NU_NmCLANG           =  gNuTmpREF_CREATE =  function(){  return xJC_aIEPTtqIDX_Ersvslot("NU_NmCLANG"        ); } ;  gNuTmpREF_CREATE() ;
	    const NU_NmVulkanGpuSPV    =  gNuTmpREF_CREATE =  function(){  return xJC_aIEPTtqIDX_Ersvslot("NU_NmVulkanGpuSPV" ); } ;  gNuTmpREF_CREATE() ;
	    const NU_NmVulkanGpuTESC   =  gNuTmpREF_CREATE =  function(){  return xJC_aIEPTtqIDX_Ersvslot("NU_NmVulkanGpuTESC"); } ;  gNuTmpREF_CREATE() ;
	    const NU_NmVulkanGpuAUTO   =  gNuTmpREF_CREATE =  function(){  return xJC_aIEPTtqIDX_Ersvslot("NU_NmVulkanGpuAUTO"); } ;  gNuTmpREF_CREATE() ;  /*.. deref */gNuTmpREF_CREATE =  undefined ;

	// _} <-END

	//    | _2
	//    v
	// v NOTE  make an OBJECT.. with KEYS, and then the LIST 
	// . of EXTENTIONS to use for the FILES in that whatever
	// . then use the `KEY` the 0th thing in the `OBJECT LIST`
	// . to use a the BUT that all EXTENTIONS start at
	// _{ <-START

	    // v
	    const JcWYTIWYGtOPT_WEB =
	    		//[ LIST LABEL  |NAM| EXT  ]
	            { "JcWYTIWYGtOPT_WEB"      :  undefined //FALLBACK LANGUAGE TABLE APPLIED WHEN NO EXT MATCH FOUND, UTILL ONE IS FOUND ELSE REPEAT DEFINES OF UNDEFINED.. UNTILL NOT `UNDEFINED`
	            , "JcWYTIWYGtOPT_WEB_"     :  undefined
	            , "JcWYTIWYGtOPT_WEB_php"  :  xJC_aIEPTtqIDX_E.NU_NmPLACEBO
	            , "JcWYTIWYGtOPT_WEB_html" :  xJC_aIEPTtqIDX_E.NU_NmWebPHP
	            , "JcWYTIWYGtOPT_WEB_css"  :  xJC_aIEPTtqIDX_E.NU_NmWebHTML
	            , "JcWYTIWYGtOPT_WEB_js"   :  xJC_aIEPTtqIDX_E.NU_NmWebJS
	            } ;

	    // v
	    const JcWYTIWYGtOPT_CLANG =
	    		//[ LIST LABEL  |NAM  |EXT]
	            { "JcWYTIWYGtOPT_CLANG"   :  undefined //FALLBACK LANGUAGE TABLE APPLIED WHEN NO EXT MATCH FOUND, UTILL ONE IS FOUND ELSE REPEAT DEFINES OF UNDEFINED.. UNTILL NOT `UNDEFINED`
	            , "JcWYTIWYGtOPT_CLANG_"  :  undefined
	            , "JcWYTIWYGtOPT_CLANG_c" :  xJC_aIEPTtqIDX_E.NU_NmCLANG
	            , "JcWYTIWYGtOPT_CLANG_h" :  xJC_aIEPTtqIDX_E.NU_NmCLANG
	            } ;

	    // v
	    const JcWYTIWYGtOPT_CPP =
	    		//[ LIST LABEL  |NAM|EXT  ]
	            { "JcWYTIWYGtOPT_CPP"     :  undefined //FALLBACK LANGUAGE TABLE APPLIED WHEN NO EXT MATCH FOUND, UTILL ONE IS FOUND ELSE REPEAT DEFINES OF UNDEFINED.. UNTILL NOT `UNDEFINED`
	            , "JcWYTIWYGtOPT_CPP_"    :  undefined
	            , "JcWYTIWYGtOPT_CPP_cpp" :  xJC_aIEPTtqIDX_E.NU_NmCLANG
	            , "JcWYTIWYGtOPT_CPP_h"   :  xJC_aIEPTtqIDX_E.NU_NmCLANG
	            } ;

	    // v
	    const JcWYTIWYGtOPT_VULKANgpu =
	    		//[ LIST LABEL  |NAM      |EXT   ]
	            { "JcWYTIWYGtOPT_VULKANgpu"      :  xJC_aIEPTtqIDX_E.NU_NmVulkanGpuAUTO //FALLBACK LANGUAGE TABLE APPLIED WHEN NO EXT MATCH FOUND, UTILL ONE IS FOUND ELSE REPEAT DEFINES OF UNDEFINED.. UNTILL NOT `UNDEFINED`
	            , "JcWYTIWYGtOPT_VULKANgpu_"     :  undefined
	            , "JcWYTIWYGtOPT_VULKANgpu_vert" :  xJC_aIEPTtqIDX_E.NU_NmPLACEBO
	            , "JcWYTIWYGtOPT_VULKANgpu_frag" :  undefined
	            , "JcWYTIWYGtOPT_VULKANgpu_comp" :  undefined
	            , "JcWYTIWYGtOPT_VULKANgpu_geom" :  xJC_aIEPTtqIDX_E.NU_NmPLACEBO
	            , "JcWYTIWYGtOPT_VULKANgpu_tesc" :  xJC_aIEPTtqIDX_E.NU_NmVulkanGpuTESC
	            , "JcWYTIWYGtOPT_VULKANgpu_tese" :  xJC_aIEPTtqIDX_E.NU_NmPLACEBO
	            , "JcWYTIWYGtOPT_VULKANgpu_task" :  xJC_aIEPTtqIDX_E.NU_NmPLACEBO
	            , "JcWYTIWYGtOPT_VULKANgpu_mesh" :  undefined
	            , "JcWYTIWYGtOPT_VULKANgpu_spv"  :  xJC_aIEPTtqIDX_E.NU_NmVulkanGpuSPV
	            , "JcWYTIWYGtOPT_VULKANgpu_glsl" :  undefined
	            , "JcWYTIWYGtOPT_VULKANgpu_hlsl" :  xJC_aIEPTtqIDX_E.NU_NmPLACEBO
	            } ;

	// _} <-END

	//    | _3
	//    V
	// ! WYTIWYG - What.You.Table.Is.What.You.Get  .. *theoretically perfect - block scope parser.  **until I put it on GitHub, and if anyone can PROVE a basic block scope parsing scenerio where it fails, and its not their table that is a failure but actually this.. perfect, untill. and if not whatever.
	// _ impractically spec-tactical!
	//note  
	//note  + FSM OPCODES             
	//note  _ o.  ierc    // type|     ?
	//note  _ o.  ifxt    //    <- r+0 G
	//note  _ o.  rpush   // type| STK++
	//note  _ o.  rpop    //       STK--
	//note  _ o.  fpush   // type| STK++
	//note  _ o.  fpri    //       STK~0
	//note  _ o.  frep    //       STK~1
	//note  _ o.  fcat    //       STK~2
	//note  _ o.  fpop    //       STK--
	//note  _ o.  ijbra   // type|   c L
	//note  _ o.  ijbrb   //    ->   c L
	//note  _ o.  ijarb   //    ->   c L
	//note  _ o.  ijara   //    ->   c L
	//note  _ o.  ijbrt   //    ->   c L
	//note  _ o.  ijart   //    ->   c L
	//note  _ o.  iseta   // type|   c S
	//note  _ o.  isetb   //    ->   c S
	//note  _ o.  isets   //    ->   c S
	//note  _ o.  iabr    // type|   c G
	//note  _ o.  iabl    //    ->   c G
	//note  _ o.  iabs    //    ->   c G
	//note  _ o.  igoto   // type| e+0 G
	//note  _ o.  vortex  // type| r+1 V
	//note  _ o.  vortea  //    <- r+1 V
	//note  _ o.  vorteb  //    <- r+1 V
	//note  _ o.  vorizz  //    -> e+2 V
	//note  _ o.  voflex  //    -> e+3 V
	//note  
	// v ENROLL A PARSER TABLE TO THE RESERVED SLOTS AT `_1` ABOVE
	JcaIEPTtT.tENROLL( 	JCqNAM("NUdbg_NmPLACEBO") // ASCII NAME
	// -
	,JCqOWE(xOWE_E.NUdbg_NmPLACEBO) // RESERVED SLOT ENUM AT `_1` ABOVE
	// -
	,JCqS1(  JCqK("&",)
	      ,  JCqK("*/",)
	      ,  JCqK("{",)
	      ,  JCqK("^",)
	      ,  JCqK("?",)
	      )  //J-CqS1
	// -
	,JCqS2(  JCqT(56, JCqK("string",) )
	      ,  JCqT(69, JCqK("!",) )
	      ,  JCqT(32, JCqK(" ",) )
	      )  //J-CqS2
	// -
	,JCqS3(  JCqI(69)
	      )  //J-CqS3
	// -
	,JCqS4(  JCqK("/*",)
	      )  //J-CqS4
	// -
	,JCqDG(  JCqC(cOWE_E.NUdbg_NmPLACEBO[0]  )(JCqM(mOWE_E.NUdbg_NmPLACEBO[0],  (JCqKA(""  ,)(  igoto(  pyGT,  null,  qV(                         cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) )),  JCqERM(" ! ERR| ErrorHERE.")
	                                                                            ,JCqKA(""  ,)(  igoto(  pyLT,  null,  qV(                         cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) )),  JCqWRN(" ! WRN| WarningHERE.")
	                                                                            									      //  v to change tables, via the push, pop, jump, whatever operation.. they go before the path argument
	                                                                            ,JCqKA(""  ,)(  fpush(         null,  qV( xOWE_E.NUdbg_NmPLACEBO, cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) )),  JCqLOG(" ! LOG| LogHERE.")
	                                                                            ,JCqKA(""  ,)(  igoto(  pyNA,  null,  qV(                         cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) )),  JCqBRK(" ! BRK| BreakCleanSlateAT.")
	                                                                            ))     
	                                          ,JCqM(mOWE_E.NUdbg_NmPLACEBO[1],  (JCqKA("x"  ,)(  igoto(  qV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("{"  ,)(  igoto(  qV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("{"  ,)(  igoto(  qV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("{"  ,)(  igoto(  qV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("{"  ,)(  igoto(  qV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ))     
	                                          ,JCqM(mOWE_E.NUdbg_NmPLACEBO[2],  (JCqKA("{"  ,)(  igoto(  qV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA(""   ,)(  igoto(  qV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("{"  ,)(  igoto(  qV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("{"  ,)(  igoto(  qV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("{"  ,)(  igoto(  qV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ))     
	                                          )                                 //J-CqC
	      ,  JCqC(cOWE_E.NUdbg_NmPLACEBO[1]  )(JCqM(mOWE_E.NUdbg_NmPLACEBO[0],  (JCqKA(" "  ,)(  igoto(  pyGT,  null,  JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) )),  JCqERM(" ! ERR| ErrorHERE.")
	                                                                            ,JCqKA(" "  ,)(  igoto(  pyLT,  null,  JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) )),  JCqWRN(" ! WRN| WarningHERE."),  JCqLOG(" ! LOG| if more then a single `EXCEPTON PARAM` exist AFTER a thing, then yea, whatever..")
	                                                                            ,JCqKA(""   ,)(  igoto(         null,  JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) )),  JCqLOG(" ! LOG| LogHERE.")
	                                                                            ,JCqKA(""   ,)(  igoto(         null,  JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) )),  JCqBRK(" ! BRK| BreakCleanSlateAT.")
	                                                                            ))
	                                          ,JCqM(mOWE_E.NUdbg_NmPLACEBO[1],  (JCqKA("?"       ,)(  igoto(  null,  JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("if"      ,)(  igoto(         JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("else"    ,)(  igoto(         JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("endif"   ,)(  igoto(         JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("pragma"  ,)(  igoto(         JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("line"    ,)(  igoto(         JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA(""        ,)(  igoto(         JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ))     
	                                          ,JCqM(mOWE_E.NUdbg_NmPLACEBO[2],  (JCqKA("{"  ,)(  igoto(                JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA(""   ,)(  igoto(  pyLT,  null,  JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ))     
	                                          )                                 //J-CqC
	      ,  JCqC(cOWE_E.NUdbg_NmPLACEBO[2]  )(JCqM(mOWE_E.NUdbg_NmPLACEBO[0],  (JCqKA(" "  ,)(  igoto(  pyGT,  null,  JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) )),  JCqERM(" ! ERR| ErrorHERE.")
	                                                                            ,JCqKA(" "  ,)(  igoto(  pyLT,  null,  JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) )),  JCqWRN(" ! WRN| WarningHERE.")
	                                                                            ,JCqKA(""   ,)(  igoto(         null,  JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) )),  JCqLOG(" ! LOG| LogHERE.")
	                                                                            ,JCqKA(""   ,)(  igoto(         null,  JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) )),  JCqBRK(" ! BRK| BreakCleanSlateAT."),  JCqLOG(" ! LOG| it FIALED to parse as `JavaScrip-STRICT` fall back to parse as `JavaScript-NON_STRICT` dump whatever was..")
	                                                                            ,JCqKA("{"  ,)(  igoto(                JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("{"  ,)(  igoto(                JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ))     
	                                          ,JCqM(mOWE_E.NUdbg_NmPLACEBO[1],  (JCqKA("46" ,)(  igoto(  null,  JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("{"  ,)(  igoto(         JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("{"  ,)(  igoto(         JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("{"  ,)(  igoto(         JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("{"  ,)(  igoto(         JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ))     
	                                          ,JCqM(mOWE_E.NUdbg_NmPLACEBO[2],  (JCqKA("{"  ,)(  igoto(                JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA(""   ,)(  igoto(  pyLT,  null,  JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("{"  ,)(  igoto(                JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("{"  ,)(  igoto(                JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ,JCqKA("{"  ,)(  igoto(                JCqV(cOWE_E.NUdbg_NmPLACEBO[0],mOWE_E.NUdbg_NmPLACEBO[0]) ))
	                                                                            ))     
	                                          )                                 //J-CqC
	)/*J-CqDG*/) ;


	//    | ! _4
	//    v
	// v WHEN DONE  ..files or flders to parse are passed in, like this testing blob mess
	// . the file parser job commands, and a diagram of these commands and what they handle/enable/disable/whatever is also needed here later
	// _ o.  "define"
	// _ o.  "assign"
	// _ o.  "disown"
	// _ o.  "active"
	// _ o.  "ignore"
	// _ o.  "enable"
	// _ o.  "flacid"
	// _ o.  "bubble"
	JcWYTIWYGtT.tOUT_FlatBIN(   
	{ dryrun:  ((0)?true:false)      // v SET THIS UP NOW... F.
	, o_all:   "/home/jon/Desktop/Ex_TumblrMaker/_TryHERE/_ TryOUT/"
	},[0

	    // v
	    ,WyAssign(
	     [ null?TiARG( ["/","home/","jon/","Desktop/","JC-SquirrelWorld!!/","index.","php"],  JcWYTIWYGtOPT_WEB ) : null
	     , true?TiARG( ["/","home/","jon/","Desktop/","JC-SquirrelWorld!!/","home.","html"],  JcWYTIWYGtOPT_WEB ) : null
	     , null?TiARG( ["/","home/","jon/","Desktop/","JC-SquirrelWorld!!/","script.","js"],  JcWYTIWYGtOPT_WEB ) : null
	     , null?TiARG( ["/","home/","jon/","Desktop/","JC-SquirrelWorld!!/","style.","css"],  JcWYTIWYGtOPT_WEB ) : null
	     ] )
	    ,"assign"
	        ,true?{ kTi_IN:["/","home/","jon/","Desktop/","JC-SquirrelWorld!!/","index.","php"], kTi_OWE: JcWYTIWYGtOPT_WEB }:null
	    ,"assign"
	        ,null?{ kTi_IN:["/","home/","jon/","Desktop/","JC-SquirrelWorld!!/","home.","html"], kTi_OWE: JcWYTIWYGtOPT_WEB }:null
	        ,true?{ kTi_IN:["/","home/","jon/","Desktop/","JC-SquirrelWorld!!/","script.","js"], kTi_OWE: JcWYTIWYGtOPT_CLANG }:null
	        ,true?{ kTi_IN:["/","home/","jon/","Desktop/","JC-SquirrelWorld!!/","style.","css"], kTi_OWE: JcWYTIWYGtOPT_WEB }:null

	        ,true?{ kTi_IN:["/","home/","jon/","Desktop/","JC-SquirrelWorld!!/","main.","c"], kTi_OWE: /*XENU*/xJC_aIEPTtqIDX_E.NU_NmCLANG }:null


	    //     | THIS.. NEED TO MAKE IT SKIP ANY OPERATIONS
	    //     | THAT ARE NOT THE `ASSIGN OPERATION` CONSIDER THEM
	    //     | AS AN ERROR, THE REST ARE SETUP, THE CONTROLL FLOW
	    //     | IS NOT IMPLIMENTED YET, MAKE SURE IT WILL BYPASS
	    //     | FLAG AS ERROR.. MAKE AN `MANGLE - INVALID OPERATION` TO REPLACE
	    //     | IT WITH, IN THE LIST THAT IS PASSED IN, TO CATCH
	    //     | AND RESOLVE THINGS THAT ARE INVALID, WITH A CATCH ALL
	    //     | SO IT CAN HAVE A `GRACEFULL FAILURE` STRATAGY
	    // v   v
	    ,WyAssign(
	     [ TiARG( ["/","home/","jon/","Desktop/","Ex_TumblrMaker/","New Folder./","foo.","html"], JcWYTIWYGtOPT_CPP )
	     ])

	    // v
	    ,WyAssign(
	     [ TiARG( ["/","home/","jon/","Desktop/","Ex_TumblrMaker/","New Folder./","foo.","css"], xJC_aIEPTtqIDX_E.NU_NmPLACEBO )
	     , TiARG( ["/","home/","jon/","Desktop/","Ex_TumblrMaker/","New Folder./","foo.","js"], JcWYTIWYGtOPT_VULKANgpu)

	        // v NOTE  --
	        //x  ! OK| entry, the ERR BLOCK. (1
	        //x  `kTiERM2(`

	        // v #JcWYTIWYGtBUILD_PathTiANY_VISUALTRACEallwaysOnGUARD (A.) **ARG-IN
	        ,(JcWYTIWYGtBUILD_PathTiANY_VISUALTRACEallwaysOnGUARDfix_UMOM_A? UMOM : undefined)

	        // v AND THESE  ..
	        ,false
	        ,undefined
	        //todo  ,0 // ..make a `SANATIZE OBJECT`, then encapsolate things that are NOT VALID

	     ])


	    // v SUPPORT AS LIST ALSO  --
	    ,"disown"
	       ,{/*FILE| */ [kTi_IN]:["/","home/","jon/","Desktop/","Ex_TumblrMaker/","dir123/","6ljfsfd.","txt"] }
	       ,{/*FILE| */ [kTi_IN]:["/","home/","jon/","Desktop/","Ex_TumblrMaker/","dir123/","fjskl.","txt"] }
	       ,{/*FILE| */ [kTi_IN]:["/","home/","jon/","Desktop/","Ex_TumblrMaker/","dir123/","abcdfdsd"] }
	    ,"define"
	       ,[[[{/*FILE| */ [kTi_IN]:["/","home/","jon/","Desktop/","Ex_TumblrMaker/","dir123/","6ljfsfd-x.","txt"] }],[]]]
	    ,"assign"
	        ,{/*FILE| */ [kTi_IN]:["/","home/","jon/","Desktop/","Ex_TumblrMaker/","dir123/","6ljfsfd.","txt"], [kTi_OWE]:xJC_aIEPTtqIDX_E.NU_NmPLACEBO }
	       ,{/*FILE| */ [kTi_IN]:["/","home/","jon/","Desktop/","Ex_TumblrMaker/","dir123/","6ljfsfd.","txt"], [kTi_OWE]:xJC_aIEPTtqIDX_E.NUoldcode_LangCpreprocessor_TABLE }
	       ,{/*FILE| */ [kTi_IN]:["/","home/","jon/","Desktop/","Ex_TumblrMaker/","dir123/","6ljfsfd.","txt"] }
	       ,{/*FILE| */ [kTi_IN]:["/","home/","jon/","Desktop/","Ex_TumblrMaker/","dir123/","6ljfsfd.","txt"] }


	    // v
	    ,[ {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo1.","txt"], kTi_OWE:undefined }
	     , {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo2.","txt"], kTi_OWE:undefined }
	     , {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo3.","txt"], kTi_OWE:undefined }
	     ,      [ {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo4.","txt"], kTi_OWE:undefined }
	            , {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo5.","txt"], kTi_OWE:undefined }
	            ,       [ {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo6.","txt"], kTi_OWE:undefined }
	                    , {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo7.","txt"], kTi_OWE:undefined }
	                    , {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo13.","txt"], kTi_OWE:undefined }
	                    , WyAssign(
	                      [ TiARG( ["/","home/","jon/","Desktop/","Ex_TumblrMaker/","New Folder./","fooz1.","html"], JcWYTIWYGtOPT_WEB )
	                      , TiARG( ["/","home/","jon/","Desktop/","Ex_TumblrMaker/","New Folder./","fooz2.","html"], JcWYTIWYGtOPT_CLANG )
	                      , TiARG( ["/","home/","jon/","Desktop/","Ex_TumblrMaker/","New Folder./","fooz3.","html"], xJC_aIEPTtqIDX_E.NU_NmPLACEBO )
	                      //x  , [ "define"
	                      //x    , {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo6.","txt"], kTi_OWE:undefined }
	                      //x    , {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo6.","txt"], kTi_OWE:undefined }
	                      //x    , {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo6.","txt"], kTi_OWE:undefined }
	                      //x    ]
	                      , TiARG( ["/","home/","jon/","Desktop/","Ex_TumblrMaker/","New Folder./","fooz4.","html"], xJC_aIEPTtqIDX_E.NU_NmPLACEBO )
	                      ])
	                    , {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo15.","txt"], kTi_OWE:undefined }
	                    , {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo16.","txt"], kTi_OWE:undefined }
	                    , WyAssign(
	                      [ TiARG( ["/","home/","jon/","Desktop/","Ex_TumblrMaker/","New Folder./","fooz11.","html"], xJC_aIEPTtqIDX_E.NU_NmPLACEBO )
	                      , TiARG( ["/","home/","jon/","Desktop/","Ex_TumblrMaker/","New Folder./","fooz21.","html"], xJC_aIEPTtqIDX_E.NU_NmPLACEBO )
	                      , TiARG( ["/","home/","jon/","Desktop/","Ex_TumblrMaker/","New Folder./","fooz41.","html"], JcWYTIWYGtOPT_CPP )
	                      , undefined
	                      ])
	                    , {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo17.","txt"], kTi_OWE:undefined }
	                    ,       [ {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo9.","txt"], kTi_OWE:undefined }
	                            , {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo10.","txt"], kTi_OWE:undefined }
	                            , {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo11.","txt"], kTi_OWE:undefined }
	                            ]
	                    ]
	            , {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo12.","txt"], kTi_OWE:undefined }
	            ]
	     ]

	     // v THESE.. ALL FALSEY/NULL-ISH CHECK THAT THEY ARE BEING CORRECTLY PRUNED
	     ,[[],[[[undefined,null,undefined]],[],[null,[],[undefined,[],[]]]]]

	    // v NOTE  --
	    //  ,"exclude"
	        ,{/*FILE| */ [kTi_IN]:["/","home/","jon/","Desktop/","Ex_TumblrMaker/","dir123/","abc/",], [kTi_OWE]:xJC_aIEPTtqIDX_E.NU_NmPLACEBO }
	        ,{/*FILE| */ [kTi_IN]:["/","home/","jon/","Desktop/","Ex_TumblrMaker/","dir123/","def"], [kTi_OWE]:JcWYTIWYGtOPT_VULKANgpu }
	        ,{/*FILE| */ [kTi_IN]:["/","home/","jon/","Desktop/","Ex_TumblrMaker/","dir123/","ghi.","txt"], [kTi_OWE]:xJC_aIEPTtqIDX_E.NU_NmPLACEBO }
	    // ,"restate"


	    // v NOTE  --
	    //x  _ JcPANIC(" ! FFF| (A.) ; <--  ") ;
	    //x  _ JcPANIC(" ! FFF| (B.) ; <--  ") ;
	    ,"assign"
	        ,{/*FILE| */ [kTi_IN]:["/","home/","jon/","Desktop/","Ex_TumblrMaker/","dir123/","wxyz"], [kTi_OWE]:xJC_aIEPTtqIDX_E.NU_NmPLACEBO }
	        ,((0)?true:false)? {/*FILE| */ kTi_IN:["/","home/","Desktop/","foo1.","txt"], kTi_OWE:xJC_aIEPTtqIDX_E.NU_NmPLACEBO } : undefined


	    // v
	    //x  is NOT SETUP YET, for the other OPERATION

	]);


<!--
| Name | Description | Link |
|---|---|---|
| JonsScript | JavaScript engine | <-- making a full blows ES replacement for OS instead. |
| WYTIWYG | What.You.Table.Is.What.You.Get | ... did you know its 2026? this software too old. |
-->


