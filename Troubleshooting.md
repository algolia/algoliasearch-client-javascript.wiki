This has some more information about error messages:

## no hosts remaining

> There are no hosts remaining for this app.
> 
> You can retry this search, and it will try the hosts again. 
>
> appId: YOUR_APPID
>
> see: https://alg.li/client#no-hosts-remaining

This error occurs when all hosts for a certain request have been tried out and marked as "down". This does not mean that the host is actually down, but rather that all of the possible hosts have been tried. 

You can catch this error and retry the whole request once, in case the hosts are up again, or let the user continue typing with some cue. If the error persists, please contact <support@algolia.com> with information about your website, location etc. You can also use the [diagnostics tool](https://community.algolia.com/diag/) to give us more information