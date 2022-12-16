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

</details>

## FEEDBACK

<details>
<summary>Simple api collect feedback of user and push to trello</summary>

Goto feedback setting ProjectSetting -> Pancake -> Feedback

![Screenshot_4](https://user-images.githubusercontent.com/44673303/202736092-c9f6b1f5-965a-468b-b16d-2da435b864ce.jpg)

1. Get token by click to button `Get Trello API Token` and accept permissions for application and copy token
2. Paste token already copy to `Token`
3. Click button `Authenticate With Token`

![Screenshot_5](https://user-images.githubusercontent.com/44673303/202736080-73b25be4-02c9-4f6a-a53c-db56e8266046.jpg)

4. Create new board and select board using for user push feedback.
5. See demo in package sample in package manager

- Image demo

![Screenshot_3](https://user-images.githubusercontent.com/44673303/202736089-ba77a2e0-e234-4d8f-815e-d09187a4867a.jpg)
