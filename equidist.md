# `equidist`

The `equidist` command generates a certain flavour of plain text:
**equidistant text**. Every character originating from text nodes has the
same offset as in the XML source document.

```{shell}
standoff -i Trawr-Gesang.xml equidist
```

This produces

```{txt}
                                      
                                                       
              
                
                    
                   Trawr-Gesant von der noth Christi am Oelberg in dem Garten        
                    Friedrich Spee         
                     
                          
               1649    
                           
                     
               taken from                                                             
                      
                 
               
         
            
             
                  Trawr-Gesang von der noth Christi am       lberg in dem Garten       
                
                  Bey stiller nacht           zur ersten wacht    
                  Ein     stimm sich gund      zu klagen.    
                  Jch nam in acht            waß die doch sagt;    
                  That hin mit augen schlagen.    
                 
              
             
          
      
                   
               
```

This text can be sent to an NLP or NER tool etc. And the character
offsets, this tool returns, directly references character offsets in
the XML source document. Thus, they can be feed to the internalizer.

## Configuring the filling character

The character that replaces tags can be configured.

```{shell}
standoff -i Trawr-Gesang.xml equidist -f 0x5f
```

```{txt}
______________________________________
_______________________________________________________
   ___________
      __________
         ___________
            _______Trawr-Gesant von der noth Christi am Oelberg in dem Garten________
            ________Friedrich Spee_________
         ____________
         _________________
            ___1649____
         __________________
         ____________
            ___taken from ____________________________________________________________
         _____________
      ___________
   ____________
   ______
      ______
         ____
            ______Trawr-Gesang von der noth Christi am ______lberg in dem Garten_______
            ____
               ___Bey stiller nacht__________ zur ersten wacht____
               ___Ein ____stimm sich gund_____ zu klagen.____
               ___Jch nam in acht __________ waß die doch sagt;____
               ___That hin mit augen schlagen.____
            _____
         _____
      _______
   _______
______
___________________
_______________
```

