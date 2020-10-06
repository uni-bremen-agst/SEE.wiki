# Networking

## Network

Networking can be enabled by attaching the **SEE.Net.Network** script to a GameObject and configuring as needed. Both the client and potentially the server are initialized through this script. This script also handles the voice server and the sending of packets.

## Server and Client

The **SEE.Net.Server** and the **SEE.Net.Client** connect to each other and transfer every incoming **SEE.Net.Packet** to a **SEE.Net.PacketHandler**, which handles those packets according to their type.

## Actions

Actions are commands that can contain data and can be broadcasted by every client individually. First, every action is sent to the server, where **SEE.Net.AbstractAction.ExecuteOnServer()** is executed. Then, the action is distributed to every client, where **SEE.Net.AbstractAction.ExecuteOnClient()** is executed. Note that therefore every action is executed on the server and every connecting client!

### Creation

Networked actions can be created by inheriting from **SEE.Net.AbstractAction** and overriding the necessary methods. Note that actions use **UnityEngine.JsonUtility** for (de)serialization, which limits the way action-classes can be structured. Specific limitations can be found [here](https://docs.unity3d.com/ScriptReference/JsonUtility.ToJson.html).

### Execution

Actions are executed by calling **SEE.Net.AbstractAction.Execute()** on the action. This will call both **SEE.Net.AbstractAction.ExecuteOnServer()** (if the given client hosts the server) and **SEE.Net.AbstractAction.ExecuteOnClient()** internally. If a player hosts a server, it is ensured that **SEE.Net.AbstractAction.ExecuteOnServer()** is always called before **SEE.Net.AbstractAction.ExecuteOnClient()**.

### Example

Note that the ``str`` is ``public``, so that is can be (de)serialized and thus read by every client. The server does not have to do anything in this example, so it just returns ``true`` to indicate that no error occurred. The client checks whether it is the sender and if not, prints the received message.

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

This action can be created, sent to the server and clients and executed by calling:

```csharp
new HelloWorldAction().Execute();
```