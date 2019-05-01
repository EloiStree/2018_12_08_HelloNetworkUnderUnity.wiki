Buy/Download: [Tasharen Network](https://assetstore.unity.com/packages/tools/network/networking-and-serialization-tools-tnet-3-56798)   
[Discord](https://discordapp.com/invite/tasharen) - [Forum](http://www.tasharen.com/forum/index.php)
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


# Create Object

``` cs
void OnClick ()
	{
	// ...
		// Create the object using a custom creation function defined below.
		// Note that passing "channelID" is optional. If you don't pass anything, TNet will pick one for you.
		TNManager.Instantiate(channelID, "ColoredObject", prefabName, true, pos, rot, color, autoDestroyDelay);
	}

	/// <summary>
	/// RCCs (Remote Creation Calls) allow you to pass arbitrary amount of parameters to the object you are creating.
	/// TNManager will call this function, passing a prefab to it that you should then instantiate.
	/// </summary>

	[RCC]
	static GameObject ColoredObject (GameObject prefab, Vector3 pos, Quaternion rot, Color c, float autoDestroyDelay)
	{
		// Instantiate the prefab
		GameObject go = prefab.Instantiate();

		// Set the position and rotation based on the passed values
		Transform t = go.transform;
		t.position = pos;
		t.rotation = rot;

		// Set the renderer's color as well
		go.GetComponentInChildren<Renderer>().material.color = c;

		// Destroy the object after enough time has passed
		if (autoDestroyDelay > 0f) go.DestroySelf(autoDestroyDelay);
		return go;
	}
}

```

## Channel ID

``` cs
void OnEnable ()
	{
		TNManager.onJoinChannel += OnJoinChannel;
		TNManager.onLeaveChannel += OnLeaveChannel;
	}

	void OnDisable ()
	{
		TNManager.onJoinChannel -= OnJoinChannel;
		TNManager.onLeaveChannel -= OnLeaveChannel;
	}

	void OnJoinChannel (int channelID, bool success, string error)
	{
		if (enabled && success && !TNManager.canUseUDP)
		{
			if (Application.platform == RuntimePlatform.Android ||
				Application.platform == RuntimePlatform.IPhonePlayer ||
				target == Target.Everywhere)
			{
				TNManager.noDelay = true;
			}
		}
	}
```


# Chat

``` cs
TNManager.onJoinChannel += OnJoinChannel;
		TNManager.onPlayerJoin += OnPlayerJoin;
		TNManager.onPlayerLeave += OnPlayerLeave;
		TNManager.onRenamePlayer += OnRenamePlayer;
		TNManager.onSetServerData += OnSetServerData;
		TNManager.onSetChannelData += OnSetChannelData;

TNManager.GetPlayers(channelID);  
 TNManager.playerID  
```


# Update

``` cs

Update ()
{	
// Only the player that actually owns this car should be controlling it
   if (!tno.isMine) return;
	// Objects get marked as destroyed while being transferred from one channel to another
		if (tno.hasBeenDestroyed) return;
// Don't send updates more than 20 times per second
		if (delta > 0.05f)
		{	

				tno.Send("SetAxis", Target.OthersSaved, mInput);

			tno.Send("SetRB", Target.OthersSaved, mRb.position, mRb.rotation, mRb.velocity, mRb.angularVelocity);
	}
/// <summary>
	/// RFC for the input will be called several times per second.
	/// </summary>

	[RFC]
	protected void SetAxis (Vector2 v) { mInput = v; }

	/// <summary>
	/// RFC for the rigidbody will be called once per second by default.
	/// </summary>

	[RFC]
	protected void SetRB (Vector3 pos, Quaternion rot, Vector3 vel, Vector3 angVel)
	{
		mRb.position = pos;
		mRb.rotation = rot;
		mRb.velocity = vel;
		mRb.angularVelocity = angVel;
	}


```