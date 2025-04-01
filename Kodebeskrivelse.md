# kodebeskrivelse

  ### InitApp
      kald BuildLoadingScreen
      hent data til myData variabel
      hvis der er data så kald BuildLanding ellers så kald BuildProfileView

  ### ConnectInterface
      find alle buttons fra design
      add listners til footer knapper der kalder FooterCallBack med id på knap

      find alle header buttons og tilknyt listners
      profile button skal kalde BuildProfileView
      in progress skal kande InProgressCallback
      
  ### InProgressCallback
      find alle lister med in progress items og send array til BuildNewListView 

  ### BuildLoadingScreen
      tilføj loading css class til main element og tøm html

  ### BuildLanding 
      fjern loader class
      opdater header med profil navn
      hvis der er en liste byg list view hver liste skal have onclick som kalder ListViewCallBack med 
       index i listen
      ellers skriv "Ingen todo lists Du har ingen todo lister endnu. Klik på knappen for at tilføje en ny liste."
     
     
  ### BuildNewListOverlay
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

 ### SaveData modtager et data objekt
     gem modtagne data objekt i localstorage og returner

 ### ReadData
     læs data i localstorage og returner det

 ### BuildProfileView
     clear main
     but profil edit skærm som i design
     callback ProfileCallBack "ok" eller "cancel"

 ### ProfileCallBack 
     hvis ok
      hent værdi fra navn felt. hvis tomt errormessage felt "skriv navn"
      ellers tilføj navn til profile i myData
      save mydata
      kald BuildLanding 
     ellers
      BuildLanding 

 ### FooterCallback modtager funktions string
     hvis "new"
      er state list så kald BuildNewListOverlay
      er state "item" så kald BuildNewItemOverlay

      hvis "home"
      buildLandingPage

      hvis "delete"
      er state list så kald DeleteList
      er state "item" så kald delete item

     

