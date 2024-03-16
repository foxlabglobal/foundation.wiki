### What

Better way improve performance for `Physics.Raycast` using `RaycastCommand` and `Job`


### Usage 

Attach the `RaycastManager` Component to the scene that uses raycast or leave it in a persistent scene if you want it to always exist


#### Default Raycast Of Unity

```csharp
if (Physics.Raycast(transform.position + Vector3.up, Vector3.down, out var hitInfo, 10f))
{
    OnRaycastHit(hitInfo);
}
```

#### AsyncRaycast

```csharp
private RaycastTicket _previousRaycastTicket = RaycastTicket.Invalid;

...

if (_previousRaycastTicket.IsValid())
{
    if (RaycastManager.instance.GetRaycastResult(_previousRaycastTicket, out var hitInfo))
    {
        OnRaycastHit(hitInfo);
    }
}

_previousRaycastTicket = RaycastManager.instance.RequestRaycast(transform.position + Vector3.up, Vector3.down, 10f);
```


#### Async AsyncRaycast (slow than AsyncRaycast)
```csharp
RaycastManager.instance.RequestAsyncRaycast(transform.position + Vector3.up, Vector3.down, 10f, onComplete: OnAsyncRaycastComplete);

private void OnAsyncRaycastComplete(AsyncRaycastCallbackResult result)
{
   if(!result.hit)
   {
      return;
   }

   OnRaycastHit(result.hitInfo); 
}
```


#### Example
```csharp
        private RaycastTicket _previousRaycastTicket = RaycastTicket.Invalid;

        public void UpdateAsyncRaycasts()
        {
            if (RaycastManager.instance == null) return;

            if (_previousRaycastTicket.IsValid())
            {
                if (RaycastManager.instance.GetRaycastResult(_previousRaycastTicket, out var hit)) OnRaycastHit(hit);
            }

            _previousRaycastTicket = RaycastManager.instance.RequestRaycast(transform.position + Vector3.up, Vector3.down, 10f);
        }

        private void OnRaycastHit(RaycastHit hit)
        {
            // TO_DO
        }
```
