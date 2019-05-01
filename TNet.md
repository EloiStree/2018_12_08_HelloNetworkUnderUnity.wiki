Buy/Download: [Tasharen Network](https://assetstore.unity.com/packages/tools/network/networking-and-serialization-tools-tnet-3-56798)   
Creator of TNet: [Michael Lyashenko](https://www.youtube.com/channel/UCQGZdUwzE8gmvgjomZSNFJg)   
Search: [Youtube](https://www.youtube.com/results?search_query=tnet+Unity), [Google]()

## Where to start
- [Forum](http://www.tasharen.com/forum/index.php?topic=13953.0)
  - [Overview](https://docs.google.com/document/d/1FPCPCW7iM_lGnGkWkaPkyAi66rRJa6mrKCla_-98Nu8/edit)
- Tutorial: 
  - [Beginner](https://www.youtube.com/watch?v=7oBhEwAHU5w)



-------------------
RFC Remote function call: send command to clients   
RCC Remote creation call: Create object  





# RFC
``` cs
[RequireComponent(typeof(TNObject))]
[RequireComponent(typeof(Renderer))]
public class ColoredObject : TNBehaviour
{
	Material mMat;

	protected override void Awake () { base.Awake(); mMat = GetComponent<Renderer>().material; }

	/// <summary>
	/// This function is called by the server when one of the players sends an RFC call.
	/// </summary>

	[RFC] void OnColor (Color c) { mMat.color = c; }

	/// <summary>
	/// Clicking on the object should change its color.
	/// </summary>

	void OnClick ()
	{
		Color color = Color.red;

		if (mMat.color == Color.red) color = Color.green;
		else if (mMat.color == Color.green) color = Color.blue;

		tno.Send("OnColor", Target.AllSaved, color);
	}
}

```
