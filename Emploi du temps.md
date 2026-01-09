# Mise à jour des emplois du temps

Chaque semestre, il faut mettre à jour les emplois du temps. Pour cela, il faut se rendre sur le panel admin sur l'onglet Hyperplanning. Vous aurez deux champs à remplir:
 - La version
 - Le fichiers des icals

## Récupération de la version

Pour récupérer ces informations, il faut se rendre dans promotions puis sélectionner l'une d'elle et enfin copier le lien de l'ical.

![Hyperplanning](imgs/EDT/HP%201.png)

Ensuite, rendez vous sur [ce lien](https://iutonboarding.duckdns.org/sgm/icalGen) et collez le lien dans le champ de texte tout en haut. Cela vous donnera la version dans le champ associé. Ensuite, entrez la dans le bon champ sur la page du panel admin.

__Il est obligatoire de cliquer sur envoyer pour enregistrer les modifications !__

## Création du contenu du fichier icals

Le fichiers icals, lui, doit être créé à la main. Un example ressemble à ceci:

```json
{
  "sgm_but_1": {
    "ical": "8E6DB0E24328CFF2577E1F657515F3B6EF2D5622E505C2D9F9DB65DC914753F5FDEEC4A83FE5484DB5C4344ABF1C123B",
    "td": [
      {
        "ical": "3FBC4014F8A9A789460FA14F7ED2F1497BA30BB41535E74D3E0C4792C20F6CF65ACBEF695CB3D8296A427AACEB60535D"
      },
      {
        "ical": "95E0B13FDC4A0627D0817869BE71A897FBE60603B7C958233E26474C2C3A40AB640C114B7C4E8411E3B0DA206BCA5537"
      }
    ],
    "tp": [
      {
        "ical": "69FD8BBF1F3A4491324C33FA65AB690C1EB609DDAA6ACEB60A0174E5E925F87FE9CBE6947F2AE2DF8567019036B17EF9"
      },
      {
        "ical": "BEAB0980DE4B37773EAA2D9572ADAB0D7ED1BE0D1473C707B3F6F38B186748AC0D76FA65D8C5EC19432284A934D57281"
      },
      {
        "ical": "BEAB0980DE4B37773EAA2D9572ADAB0D15F891FC24638022959861121ADCDCC3F285370BACC0B7C8B456B981D2EA1A13"
      },
      {
        "ical": "8F658A0ED8771E9654C645B711A63EECCA8372A23D2ED01E725A5456FF4E883964CBD3242F4B4D6548264132254F58F2"
      }
    ],
    "tpfab": [
      {
        "ical": "8605A69F36CC92F1486FD61768F9677CA436E713CC6B5D49205D70BEC10874EE0D587E179042CB957ACD736287EAF7DF"
      },
      {
        "ical": "B7D543EDFB33FC23E561902A85036A21426BF4C5D195BF49CDA4FA0DF3669EC4FDE4A34408D70471027B2FA0C2A8E8C8"
      },
      {
        "ical": "8F658A0ED8771E9654C645B711A63EECDEBC9523537EBB784FAC9C7C616618C83E4D1D4A28DA57B74881E39195308088"
      },
      {
        "ical": "A12093BB113DAA5591092FDB24C5A085C60C0A12BA9C764446BD57328582A2D0E89D821D750EDE9079C268521D399D3C"
      },
      {
        "ical": "B6C2A88DFEA918D0DEB0F0E745537584A52A9F56892AB1FE03D1E70E6CF35DBFF4FB5213EA42EB340EF5AFB9F6E25063"
      },
      {
        "ical": "11903D608DBECC145E02241BCFF6408F16497B29D57E49FE570C4300771448C4BAD13D5A26946DD9F54F8431436A9935"
      }
    ]
  },
  "sgm_but_2": {
    "ical": "36916400D29F36ABF34F505ED73FCF89F15FAB343DD53A17EE2367D86999CFF13C1A903ECB2C6A7C0481CEFCEE55B612",
    "td": [
      {
        "ical": "B7D543EDFB33FC23E561902A85036A21BB460006EB64C6FDD32301592A9C837F79E6B33845F973A048100E23900EBA7F"
      }
    ],
    "tp": [
      {
        "ical": "3FBC4014F8A9A789460FA14F7ED2F14984C2428D844CAA04142E90509A7008D19DCF41324CC6475FD6EECA194EF533AF"
      },
      {
        "ical": "69FD8BBF1F3A4491324C33FA65AB690C0F3462A7A5A3537E20B384D65C8805EB4072BB3B617FC6759EC73BFE7F68823B"
      }
    ],
    "tpfab": [
      {
        "ical": "DEC934A38B80C2093670019EA67DD72A410D3C3483E993712384D81B32C4AB44FD891007617E25DE8852322F3F143821"
      },
      {
        "ical": "B7D543EDFB33FC23E561902A85036A212111976DF77D0933EDBAFAB48AC6D82D3821A78ED56B0D2F914AEAEE23139EBD"
      },
      {
        "ical": "B6C2A88DFEA918D0DEB0F0E7455375848103DAB4E714F1CFC7940B7F2C9B98D3814657EADBD5E29995CFDEDE83FC3B62"
      },
      {
        "ical": "8F658A0ED8771E9654C645B711A63EEC2110AB4B4C22107A7FCCB13BEAA8A2BB1EBD6E980ACDBCE11BE269A952129858"
      },
      {
        "ical": "69FD8BBF1F3A4491324C33FA65AB690CEEDC66E570B65775012B31DC04A7943810D3AB4568BAB2709313E1B6564AF8ED"
      },
      {
        "ical": "DEC934A38B80C2093670019EA67DD72A9D24AC417383603F26B2F26DDF4B517F03963FC0D0F02131638F18C5E43FB47A"
      }
    ]
  }
}
```

### Décomposition de ce fichier

Ce fichier est décomposé en plusieurs parties. Pour commencer, nous a vons la partie qui recense les promotions, qui se présente comme ceci:

```json
{
    "nom_promotion1": ObjetJSON,
    "nom_promotion2": ObjetJSON,
    [...]
}
```

Les noms des promotions seront affichés tels quel.
Ensuite, chaque objet correspondant a une promotion (ObjetJSON dans le schéma plus haut) se décompose comme ceci:

```json
{
    "ical": "id ICAL de la promotion",
    "td": [{"ical": "id ICAL du groupe de TD 1"},{"ical": "id ICAL du groupe de TD 2"},...],
    "tp": [{"ical": "id ICAL du groupe de TP 1"},{"ical": "id ICAL du groupe de TP 2"},...],
    "tpfab": [{"ical": "id ICAL du groupe de TP Fab 1"},{"ical": "id ICAL du groupe de TP Fab 2",...}]
}
```

Les groupes de classe sont nommés sur l'affichage dans l'ordre dans lequels ils se trouvent dans le tableau associé (Le premier groupe de td sera nommé "NomPromotion TD_1", etc...).

**AVERTISSEMENT: Lors de la création du fichier, ne pas inclure des groupes qui n'ont pas d'emploi du temps, car les ID ICAL de ceux-ci ont tendance à changer facilement**

**AVERTISSEMENT 2: Les ID ICAL sont susceptibles de changer. Si c'est le cas, l'affichage des emplois du temps plantera. Il faudra alors vérifier l'ID de l'ICAL à changer. Pour cela, se référer à la section problèmes récurrents** 

### Récupérer les ID des ICALs

Pour récupérer les ID des différents ICALs, il faudra s'en occuper manuellement. Pour récupérer l'ID de l'ICAL d'une promotion, c'est la même procédure que celle détaillée pour la récupération de la version. Seule la dernière étape change, ou l'on récupère l'ID de l'ICAL depuis la page au lieu de la version.

Pour récupérer l'ID d'ical d'une classe, il suffit de spécifier celle-ci dans le champ entouré en rouge. La suite de la procédure reste la même.

### Appliquer les changements

Une fois le fichier JSON entièrement terminé, vous pourrez l'appliquer depuis le même panel que la version.

### Modifier le fichier JSON utilisé

Pour éditer le fichier JSON utilisé, il vous suffit d'aller sur le panel admin de l'affichage, dans l'onglet dédié à hyperplanning et vous pouvez récupérer le fichier en cours d'utilisation depuis le champs du bas. Passez le dans le premier outil détaillé dans la section ci-dessous, et vous pourrez le modifier. Ensuite, controlez sa syntaxe et remplacez l'ancien par le nouveau dans le champ du panel admin.

## Outils pour manipuler le json plus aisaiment

- [Revenir à un JSON lisible pour un humain](https://jsonformatter.org/)
- [Controler la syntaxe du fichier JSON](https://jsonformatter.org/json-parser)

## Problèmes récurrents

1. Un ical a expiré

Pour savoir quel ical à expiré, rendez-vous sur [ce lien](https://iutonboarding.duckdns.org/sgm/) puis faites click droit, inspecter. Dans la console devrait apparaître une erreur 404 comme celle-ci:
![ICAL expiré erreur](imgs/EDT/erreur.png)

Copiez le lien après le GET et collez le dans le champs du haut de [cette page](https://iutonboarding.duckdns.org/sgm/icalGen). Vous aurez l'ID d'ICAL fautif dans le champ tout en bas.

2. Un groupe spécial de SAE ne s'affiche pas / l'écran n'affiche pas les emplois du temps alors que je viens de modifier le JSON recensant les icals

Les groupes spéciaux de SAE ne sont pas supportés.