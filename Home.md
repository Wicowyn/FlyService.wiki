# Mon magnifique schéma !

![Schema UML](http://yuml.me/88328991)




> [Advertising||prévisualisationAdvertising();addAdvertising();deleteAdvertising()]

> [Advertising]<>-flights*>[Flight|-departure:string;-arrival:string;-dateDeparture:date;-dateArrival:date|]

> [Flight]<>-hotels*>[Hotel|-name:string;-adresse:string;-picture:picture|]

> [Adiministrator|-firstName:string;-secondName:string;-email:string;-login:string;-password:string|connect();disconnect()]