# Networking

## Network

Networking can be enabled by attaching a **SEE.Net.Network** script to a GameObject and initializing as needed. Both the client and potentially the server are initialized in this script. Also, this script handles the voice server and sending packets.

## Server and Client

The **SEE.Net.Server** and the **SEE.Net.Client** connect to each other and transfer every incoming **SEE.Net.Packet** to a **SEE.Net.PacketHandler**, which then handles those packets according to their type.

## Actions

Actions can hold data and be executed for the server and every connected client.

### Creation

Networked actions can be created by inheriting from **SEE.Net.AbstractAction** and overriding the necessary methods. Note that every action uses **UnityEngine.JsonUtility** for (de)serialization, which limits the structure of every action-class. Specific limitations can be found [here](https://docs.unity3d.com/ScriptReference/JsonUtility.ToJson.html).

### Execution

Actions are executed by calling **SEE.Net.AbstractAction.Execute()** on the action. If a player hosts a server, it is ensured that **SEE.Net.AbstractAction.ExecuteOnServer()** is always called before **SEE.Net.AbstractAction.ExecuteOnClient()**.

### Example

Note that the ``str`` is ``public``, so that is can be (de)serialized and thus read by every client. The server does not have to do anything in this example, so it just returns ``true`` to indicate that no error occurred.

```csharp
public class HelloWorldAction : AbstractAction
{
    public string str;

    public HelloWorldAction() : base(false)
    {
        str = "Hello World!";
    }

    protected override bool ExecuteOnServer => true;

    protected override bool ExecuteOnClient()
    {
        if (!IsRequester())
        {
            Debug.Log(str);
        }
        return true;
    }

    [...]
}
```