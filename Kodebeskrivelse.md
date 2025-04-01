# kodebeskrivelse

  ### InitApp
      kald BuildLoadingScreen
      hent data til myData variabel
      hvis der er data så kald BuildLanding ellers så kald BuildProfileView

  ### BuildLoadingScreen
      tilføj loading css class til main element og tøm html

 ### BuildLanding 
     fjern loader class
     opdater header med profil navn
     hvis der er en liste byg list view hver liste skal have onclick som kalder ListViewCallBack med index i listen
     ellers skriv "Ingen todo lists Du har ingen todo lister endnu. Klik på knappen for at tilføje en ny liste."
     
     
 ### BuildNewListView
      clear main
      byg inputs
      * liste navn
      * liste beskrivelse
      * liste ok og cancel buttons med listner til NewListCallBack

 ### NewListCallBack modtager Ok eller Cancel
     hvis ok
      opret ny liste i myData lists odfra data sceme
      gem data
      kald BuildLanding 
    ellers kald BuildLanding

 ### clearMain
     slet html i main element og fjern loader class

