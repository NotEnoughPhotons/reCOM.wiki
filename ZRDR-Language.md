# Introduction
In the SOCOM engine (and in previous Zipper game titles after DeathDrome), declarations of logic and variables are written to a file with a **.RDR** extension. 

These files can be compiled with a ZRDR compiler, which will then get inserted into an archive. Or, it can just exist on its own as a plain-text file.

The ZRDR language bares an uncanny resemblance to the LISP language. In fact, it is likely Zipper Interactive wrote their own LISP-like compiler/interpreter for their own engine.

Snippet from ``E3CONFIG.RDR``, shipped with a SOCOM public beta.
```lisp
mp_game_type(FOOTBOMB); Really Footbomb, but we have no type for that yet
  game_time       ( 360 )
  round_count     ( 11 )
	seals(
		players (
			(	type(mp1_seal1)	
				name("Gieger") )
			(	type(mp1_seal2)	
				name("Hutchins") )
			(	type(mp1_seal3)	
				name("Bailey") )
			(	type(mp1_seal4)	
				name("Dimone") )
			(	type(mp1_seal1)	
				name("Thomas") )
			(	type(mp1_seal2)	
				name("Hamilton") )
			(	type(mp1_seal3)	
				name("Jones") )
			(	type(mp1_seal4)	
				name("Peters") )
		)
	)
```