Depuis peu, atoum est désormais une organisation github: https://github.com/organizations/atoum
et bien évidemment, il possède son propre dépôt https://github.com/atoum/atoum

La migration n'est pas un simple fork mais une "relocalisation" du dépôt. Pour faire simple: considérer ce dépot comme nouveau.

Si vous êtes utilisez atoum dans vos projets avec composer, il vous suffit simplement de remplacer votre "require" par:
```javascript
"require":
    {
        "atoum/atoum": "dev-master"
    }
```

Si vous utilisez un fork, vous n'avez pas le choix sur github, vous devez "reforker" le nouveau dépôt de l'organisation. Pour votre dépôt local du fork, rien à changer, puisqu'il est defacto configuré sur la bonne destination.

En cas de problème dans votre "migration", n'hésitez pas à déposer une issue sur github ou me contacter directement. 