En R, on peut importer directement les données de la base postgreSQL grâce à la librairie `RPostgreSQL`. 

Pour se connecter : 

    install.packages("RPostgreSQL")
    library("RPostgreSQL")
    drv <- dbDriver("PostgreSQL") # on précise le driver
    con <- dbConnect(drv, dbname="damir", host = "192.168.1.200", user = "username", password = "password")

Pour envoyer une requête : 
    
    requete <- dbSendQuery(con, "select * from R201001")

Pour se déconnecter : 

    dbDisconnect(con)
    dbUnloadDriver(drv)

Pour en savoir plus, voir [ce tutoriel](https://code.google.com/p/rpostgresql/).
