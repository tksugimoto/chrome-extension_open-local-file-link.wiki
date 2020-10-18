## Related Links
- [Set Chrome app and extension policies (Windows) - Google Chrome Enterprise Help](https://support.google.com/chrome/a/answer/7532015)

## policy json
### Allow extensions only on specific pages
maybe.

```json
{
   "nikfmfgobenbhmocjaaboihbeocackld":{
      "runtime_blocked_hosts": ["*://*"],
      "runtime_allowed_hosts": ["https://target.example.com"]
   }
}
```

## :warning: Caution
I don't have an environment where I can verify GPOs.

I've heard that forced installation of extensions via GPO works, but site filtering doesn't.

https://chrome.google.com/webstore/detail/enable-local-file-links/nikfmfgobenbhmocjaaboihbeocackld/support

> Actually the GPO expression should be fine, however, the extension doesn't take care of the settings:
> 
>  { "nikfmfgobenbhmocjaaboihbeocackld":{ "runtime_blocked_hosts": ["*://*"], "runtime_allowed_hosts": ["https://mysite.com"] } }
> 
> This should block everything, but allow mysite.com. I was also testing it with a simple allow rule, same effect.
> What is strange for me, if I install the extension manually, I can setup manually the site list. if I push down the extension via GPO, chrome doesn't even give me the possibility to change the sites over the interface (which should be the correct behavior, IF the GPO settings have been applied properly)
> 
> Fun fact: it's exactly the same behavior with the new, chromium based Edge. Forced installation of extension via GPO works, but the site filtering does not.

Posted by Péter Rátkai - (Around 2020/10/01)
