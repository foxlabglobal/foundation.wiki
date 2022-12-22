Simple Tween engine for Unity

- **Tweening Engine**: system that allows you to animate stuff via code in an easy, concise and possibly powerful way.
- **Tween**: unit of work that takes control of a value and animates it.
- **Sequence**: special tween that, instead of taking control of a value, takes control of other tweens and animates them as a group.

### Basic Usage

This is a very simple example of how the tweening engine works.
Unity components have tweening extensions that you can call with the prefix Tween... like _TweenPosition_,
_TweenRotation_, etc.
This then returns an _ITween_ that you can play whenever you want by call `.Play()` on it;

using the following namespace `Pancake.Tween`

```csharp
using Pancake.Tween;

...

[SerializeField] private Transform target; // default position is Vector3.zero

private void Start()
{
    // move right 5 units
    ITween tween = target.TweenPosition(to: new Vector3(5f, 0, 0), duration: 1f);

    tween.Play();
}
```

### Generic Tween

This is the most flexible way of tweening and allows you to tween almost any value, either public or private, static or dynamic (shortcuts actually uses the generic tweens in the
background).

```csharp
static Tween.To(getter, setter, to, float duration, validation);
```

- **Getter**: function that gets called at the beggining to determine the starting value of the tween.
- **Setter**: function that gets called every update, while the tween is active, and returns the current value of the tween.
- **Duration**: time in seconds that the tween should take to complete.
- **Validation** (optional): funcion that gets called every update, checks if the tween should be killed. This is practical, for example, for checking if a component that is using
  has been destroyed while the tween was running.

Practical example:

```csharp
using Pancake.Tween;

...

[SerializeField] private Transform target;

private void Start()
{
    Vector3 finalValue = new Vector3(10, 0, 0);

    ITween tween = Tween.To(
        () => target.position,
        toSet => target.position = toSet,
        () => finalValue,
        duration: 1f,
        validation: () => target != null);

    tween.Play();
}
```

### Extension Method

Tween includes extension method for some known Unity objects, like _Transform_, _Rigidbody_, _Material_, _SpriteRenderer_, _Image_, _TextMeshPro_ etc.
You can start a tween directly from a reference to these objects, like:

```csharp
transform.TweenPosition(new Vector3(10, 0, 0), 1);
image.TweenColor(Color.green, 1);
canvasGroup.TweenAlpha(0, 1);
```

Notes: **If the target Unity object gets destroyed, the Tween will automatically be killed.**

### Sequence

Sequences are Tweens, but instead of animating a property or value they animate other Tweens or Sequences as a group.
Sequences can be contained inside other Sequences without any limit to the depth of the hierarchy.

A Tween can be nested only inside a single other Sequence, meaning you can't reuse the same tween in multiple Sequences.
To create a sequence, you do the following

```csharp
ISequence sequence = TweenManager.Sequence();

sequence.Append(tween1);
sequence.Append(tween2);
sequence.Append(tween3);

sequence.Play();
```

### Delay

- `CallbackTween`, `ResetableCallbackTween`, `WaitTween` can not use `.Delay()`

```csharp
        var sequense = TweenManager.Sequence();
        sequense.Join(transform.TweenPosition(Vector3.one, 1f).OnComplete(() => Debug.Log("DONE POSITION")));
        sequense.Join(transform.TweenLocalScale(Vector3.one, 1f).OnComplete(() => Debug.Log("DONE SCALE")));
        sequense.Append(new WaitTween(5));
        sequense.Append(transform.TweenPosition(Vector3.zero, 1f).OnComplete(() => Debug.Log("DONE POSITION BACK")));
        sequense.Delay(5);
        
        sequense.Play();
```

```csharp
        transform.TweenPosition(Vector3.one, 1f).OnComplete(() => Debug.Log("DONE POSITION")).Delay(5f).Play();
```

### Loop

```csharp
var sequence = TweenManager.Sequence();
        sequence.Append(GetComponent<Image>().TweenColor(Color.red, 1f));
        sequence.SetLoops(10, ResetMode.InitialValues).OnLoop(() => Debug.Log("LOOP SEQUENSE"))
            .OnComplete(()=> Debug.Log("ON COMPLETED!!!"));
        sequence.Play();
```

- for infinite loop pass `-1` as parameter

```csharp
 GetComponent<Image>().TweenColor(Color.red, 1f).SetEase(interpolator).SetLoops(-1, ResetMode.InitialValues).OnLoop(() => Debug.Log("LOOP")).Play();
```

### Synchronize

- With Unsync
<p style="text-align: center;"><img src="https://user-images.githubusercontent.com/44673303/209154278-cfcbd03d-8f52-4626-b2c6-4a9dc01c1c7e.gif" width="400"  alt=""/></p>

- With Sync
<p style="text-align: center;"><img src="https://user-images.githubusercontent.com/44673303/209154321-bcc328d5-f695-416a-82b3-7723d1177565.gif" width="400"  alt=""/></p>


Synchronize the tweens to create uniform movement between them

The syntax is very simple, you just need to call `.SyncWithPrimary()`

```csharp
ITween tween = transform.GetComponent<SpriteRenderer>().TweenColorAlpha(0, 5).SetLoops(-1, ResetMode.InitialValues);
tween.SyncWithPrimary();
tween.Play();
}
```

If you use sequence

```csharp
ISequence sequence = TweenManager.Sequence();
sequence.Append(new WaitTween(4));
sequence.Join(transform.GetComponent<SpriteRenderer>().TweenColorAlpha(.5f, 5));
sequence.Join(transform.TweenLocalScale(Vector3.one * 0.5f, 5));
sequence.SetLoops(-1, ResetMode.InitialValues);
sequence.SyncWithPrimary();
sequence.Play();
```


```csharp
ISequence sequence = TweenManager.Sequence();
sequence.Append(transform.GetComponent<SpriteRenderer>().TweenColorAlpha(.5f, 5));
sequence.Append(new WaitTween(4));
sequence.Append(transform.TweenLocalScale(Vector3.one * 0.5f, 5));
sequence.SetLoops(-1, ResetMode.InitialValues);
sequence.SetTimeScale(timeMode: TimeMode.Normal);
sequence.SyncWithPrimary();
sequence.Play();
```

When you Play multiple tween with the other syntax they will synchronize in speed

Method SyncWithPrimary there are two parameters, the tween to play and the key, if you do not specify the key, they will rely on the duration to determine the tween marked as SyncWithPrimary to be synchronized together.


If you want to manually sync or unsync you can check out the following methods

```csharp
float elapsed;
.Goto(elapsed);
```

```csharp
.Unsync();
```

```csharp
.UnsyncAll();
```

```csharp
.SyncAgain();
```





