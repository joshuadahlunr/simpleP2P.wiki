
# src/simplep2p.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[P2PMessage](Classes/structP2PMessage.md)** <br>Structure representing a P2P message.  |
| struct | **[P2PKey](Classes/structP2PKey.md)** <br>Structure representing a P2P cryptopgraphic private key.  |
| struct | **[P2PInitializationArguments](Classes/structP2PInitializationArguments.md)** <br>Structure representing the initialization arguments for P2P networking.  |

## Types

|                | Name           |
| -------------- | -------------- |
| typedef int | **[P2PTopic](#typedef-p2ptopic)** <br>Alias for the P2P topic.  |
| typedef bool(*)(P2PMessage *) | **[P2PMsgCallback](#typedef-p2pmsgcallback)**  |
| typedef bool(*)() | **[P2PVoidCallback](#typedef-p2pvoidcallback)**  |
| typedef bool(*)(char *) | **[P2PPeerCallback](#typedef-p2ppeercallback)**  |
| typedef bool(*)(P2PTopic) | **[P2PTopicCallback](#typedef-p2ptopiccallback)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| [P2PKey](Classes/structP2PKey.md) | **[p2p_generate_key](#function-p2p-generate-key)**()<br>Generates a P2P key.  |
| [P2PKey](Classes/structP2PKey.md) | **[p2p_null_key](#function-p2p-null-key)**()<br>Returns a null P2P key.  |
| [P2PInitializationArguments](Classes/structP2PInitializationArguments.md) | **[p2p_default_initialize_args](#function-p2p-default-initialize-args)**()<br>Returns the default initialization arguments for P2P network.  |
| [P2PInitializationArguments](Classes/structP2PInitializationArguments.md) | **[p2p_initialize_args_from_strings](#function-p2p-initialize-args-from-strings)**(const char * listenAddress, const char * discoveryTopic, [P2PKey](Classes/structP2PKey.md) identity, double connectionTimeout, bool verbose)<br>Returns the initialization arguments for P2P network based on provided strings.  |
| P2PTopic | **[p2p_initialize](#function-p2p-initialize)**([P2PInitializationArguments](Classes/structP2PInitializationArguments.md) args)<br>Initializes P2P network with the provided arguments.  |
| void | **[p2p_shutdown](#function-p2p-shutdown)**()<br>Shuts down P2P network.  |
| char * | **[p2p_local_id](#function-p2p-local-id)**()<br>Returns the local hashed ID for P2P network.  |
| P2PTopic | **[p2p_subscribe_to_topic](#function-p2p-subscribe-to-topic)**(const char * name)<br>Subscribes to a topic with the provided name.  |
| P2PTopic | **[p2p_subscribe_to_topicn](#function-p2p-subscribe-to-topicn)**(const char * name, int nameSize)<br>Subscribes to a topic with the provided name limiting the string's size.  |
| P2PTopic | **[p2p_find_topic](#function-p2p-find-topic)**(const char * name)<br>Finds a topic with the provided name.  |
| P2PTopic | **[p2p_find_topicn](#function-p2p-find-topicn)**(const char * name, int nameSize)<br>Finds a topic with the provided name limiting the string's size.  |
| char * | **[p2p_topic_name](#function-p2p-topic-name)**(P2PTopic topicID)<br>Returns the name of the specified P2P topic.  |
| bool | **[p2p_leave_topic](#function-p2p-leave-topic)**(P2PTopic id)<br>Leaves the specified P2P topic.  |
| bool | **[p2p_broadcast_message](#function-p2p-broadcast-message)**(const char * message, P2PTopic topicID)<br>Broadcasts a message to the specified P2P topic with the provided message.  |
| bool | **[p2p_broadcast_messagen](#function-p2p-broadcast-messagen)**(const char * message, int messageSize, P2PTopic topicID)<br>Broadcasts a message to the specified P2P topic with the provided message limited to size.  |
| void | **[p2p_set_message_callback](#function-p2p-set-message-callback)**(P2PMsgCallback callback)<br>Sets the message callback function for P2P network.  |
| void | **[p2p_set_peer_connected_callback](#function-p2p-set-peer-connected-callback)**(P2PPeerCallback callback)<br>Sets the peer connected callback function for P2P network.  |
| void | **[p2p_set_peer_disconnected_callback](#function-p2p-set-peer-disconnected-callback)**(P2PPeerCallback callback)<br>Sets the peer disconnected callback function for P2P network.  |
| void | **[p2p_set_topic_subscribed_callback](#function-p2p-set-topic-subscribed-callback)**(P2PTopicCallback callback)<br>Sets the topic subscribed callback function for P2P network.  |
| void | **[p2p_set_topic_unsubscribed_callback](#function-p2p-set-topic-unsubscribed-callback)**(P2PTopicCallback callback)<br>Sets the topic unsubscribed callback function for P2P network.  |
| void | **[p2p_set_connected_callback](#function-p2p-set-connected-callback)**(P2PVoidCallback callback)<br>Sets the connected callback function for P2P network.  |
| void | **[p2p_set_disconnected_callback](#function-p2p-set-disconnected-callback)**(P2PVoidCallback callback)<br>Sets the disconnected callback function for P2P network.  |

## Types Documentation

### typedef P2PTopic

```cpp
P2PTopic;
```

Alias for the P2P topic. 

### typedef P2PMsgCallback

```cpp
typedef bool(* P2PMsgCallback) (P2PMessage *);
```


### typedef P2PVoidCallback

```cpp
typedef bool(* P2PVoidCallback) ();
```


### typedef P2PPeerCallback

```cpp
typedef bool(* P2PPeerCallback) (char *);
```


### typedef P2PTopicCallback

```cpp
typedef bool(* P2PTopicCallback) (P2PTopic);
```

### P2PInitializationArguments



Structure representing the initialization arguments for P2P networking.  [More...](#detailed-description)


`#include <simplep2p.h>`

#### Public Attributes

|                | Name           |
| -------------- | -------------- |
| const char * | **[listenAddress](Classes/structP2PInitializationArguments.md#variable-listenaddress)** <br>The listen address.  |
| long long | **[listenAddressSize](Classes/structP2PInitializationArguments.md#variable-listenaddresssize)** <br>The size of the listen address.  |
| const char * | **[discoveryTopic](Classes/structP2PInitializationArguments.md#variable-discoverytopic)** <br>The discovery topic.  |
| long long | **[discoveryTopicSize](Classes/structP2PInitializationArguments.md#variable-discoverytopicsize)** <br>The size of the discovery topic.  |
| [P2PKey](Classes/structP2PKey.md) | **[identity](Classes/structP2PInitializationArguments.md#variable-identity)** <br>The P2P key identity.  |
| double | **[connectionTimeout](Classes/structP2PInitializationArguments.md#variable-connectiontimeout)** <br>The time in seconds to try connecting before giving up.  |
| bool | **[verbose](Classes/structP2PInitializationArguments.md#variable-verbose)** <br>The verbose flag.  |

#### Detailed Description

```cpp
struct P2PInitializationArguments;
```

Structure representing the initialization arguments for P2P networking. 

This structure holds the initialization arguments for P2P networking, including the listen address, listen address size, discovery topic, discovery topic size, P2P key identity, and verbose flag. 

#### Public Attributes Documentation

##### variable listenAddress

```cpp
const char * listenAddress;
```

The listen address. 

##### variable listenAddressSize

```cpp
long long listenAddressSize;
```

The size of the listen address. 

##### variable discoveryTopic

```cpp
const char * discoveryTopic;
```

The discovery topic. 

##### variable discoveryTopicSize

```cpp
long long discoveryTopicSize;
```

The size of the discovery topic. 

##### variable identity

```cpp
P2PKey identity;
```

The P2P key identity. 

##### variable connectionTimeout

```cpp
double connectionTimeout;
```

The time in seconds to try connecting before giving up. 

##### variable verbose

```cpp
bool verbose;
```

The verbose flag. 

### P2PKey



Structure representing a P2P cryptopgraphic private key.  [More...](#detailed-description)


`#include <simplep2p.h>`

#### Public Attributes

|                | Name           |
| -------------- | -------------- |
| char * | **[data](Classes/structP2PKey.md#variable-data)**  |
| int | **[size](Classes/structP2PKey.md#variable-size)**  |

#### Detailed Description

```cpp
struct P2PKey;
```

Structure representing a P2P cryptopgraphic private key. 

This structure holds the data and size of a P2P private key used for identification. 

#### Public Attributes Documentation

##### variable data

```cpp
char * data;
```


##### variable size

```cpp
int size;
```

### P2PMessage



Structure representing a P2P message.  [More...](#detailed-description)


`#include <simplep2p.h>`

Inherited by [p2p::Message](Classes/structp2p_1_1Message.md)

#### Public Attributes

|                | Name           |
| -------------- | -------------- |
| char * | **[from](Classes/structP2PMessage.md#variable-from)** <br>???  |
| char * | **[data](Classes/structP2PMessage.md#variable-data)** <br>The content of the message.  |
| char * | **[seqno](Classes/structP2PMessage.md#variable-seqno)** <br>The sequence number of the message.  |
| char * | **[topic](Classes/structP2PMessage.md#variable-topic)** <br>The topic of the message.  |
| char * | **[signature](Classes/structP2PMessage.md#variable-signature)** <br>???  |
| char * | **[key](Classes/structP2PMessage.md#variable-key)** <br>The key of the message.  |
| char * | **[id](Classes/structP2PMessage.md#variable-id)** <br>The ID of the message.  |
| char * | **[received_from](Classes/structP2PMessage.md#variable-received-from)** <br>The sender of the message.  |

#### Detailed Description

```cpp
struct P2PMessage;
```

Structure representing a P2P message. 

This structure holds the fields of a P2P message, including 'from', 'data', 'seqno', 'topic', 'signature', 'key', 'id', and 'received_from'. 

#### Public Attributes Documentation

##### variable from

```cpp
char * from;
```

??? 

##### variable data

```cpp
char * data;
```

The content of the message. 

##### variable seqno

```cpp
char * seqno;
```

The sequence number of the message. 

##### variable topic

```cpp
char * topic;
```

The topic of the message. 

##### variable signature

```cpp
char * signature;
```

??? 

##### variable key

```cpp
char * key;
```

##The key of the message. 

### variable id

```cpp
char * id;
```

The ID of the message. 

##### variable received_from

```cpp
char * received_from;
```

The sender of the message. 



## Functions Documentation

### function p2p_generate_key

```cpp
P2PKey p2p_generate_key()
```

Generates a P2P key. 

**Return**: The generated P2P key. 

**Note**: the data pointer is heap allocated and needs to be freed by the caller 

This function generates a P2P key by calling the corresponding Go function and returns the generated key.


### function p2p_null_key

```cpp
P2PKey p2p_null_key()
```

Returns a null P2P key. 

**Return**: The null P2P key. 

This function returns a null P2P key with data set to NULL and size set to 0.


### function p2p_default_initialize_args

```cpp
P2PInitializationArguments p2p_default_initialize_args()
```

Returns the default initialization arguments for P2P network. 

**Return**: The default initialization arguments. 

This function returns the default initialization arguments for P2P network.


### function p2p_initialize_args_from_strings

```cpp
P2PInitializationArguments p2p_initialize_args_from_strings(
    const char * listenAddress,
    const char * discoveryTopic,
    P2PKey identity,
    double connectionTimeout,
    bool verbose
)
```

Returns the initialization arguments for P2P network based on provided strings. 

**Parameters**: 

  * **listenAddress** The listen address string. 
  * **discoveryTopic** The discovery topic string. 
  * **identity** The P2P key identity. 
  * **connectionTimeout** The time (in seconds) to wait for a connection before giving up. 
  * **verbose** The verbose flag. 


**Return**: The initialization arguments. 

This function returns the initialization arguments for P2P network based on provided strings.


### function p2p_initialize

```cpp
P2PTopic p2p_initialize(
    P2PInitializationArguments args
)
```

Initializes P2P network with the provided arguments. 

**Parameters**: 

  * **args** The initialization arguments. 


**Return**: The initial P2P Topic ID. 

This function initializes P2P network with the provided arguments by calling the corresponding Go function.


### function p2p_shutdown

```cpp
void p2p_shutdown()
```

Shuts down P2P network. 

This function shuts down P2P network by calling the corresponding Go function. 


### function p2p_local_id

```cpp
char * p2p_local_id()
```

Returns the local hashed ID for P2P network. 

**Return**: The local hashed ID. 

**Note**: This pointer is heap allocated and must be freed by the caller! 

This function returns the local hashed ID for P2P network by calling the corresponding Go function.


### function p2p_subscribe_to_topic

```cpp
P2PTopic p2p_subscribe_to_topic(
    const char * name
)
```

Subscribes to a topic with the provided name. 

**Parameters**: 

  * **name** The name of the topic. 


**Return**: The subscribed P2P topic ID. 

This function subscribes to a topic with the provided name by calling the corresponding Go function.


### function p2p_subscribe_to_topicn

```cpp
P2PTopic p2p_subscribe_to_topicn(
    const char * name,
    int nameSize
)
```

Subscribes to a topic with the provided name limiting the string's size. 

**Parameters**: 

  * **name** The name of the topic. 
  * **nameSize** The size of the name. 


**Return**: The subscribed P2P Topic ID. 

This function subscribes to a topic with the provided name and size by calling the corresponding Go function.


### function p2p_find_topic

```cpp
P2PTopic p2p_find_topic(
    const char * name
)
```

Finds a topic with the provided name. 

**Parameters**: 

  * **name** The name of the topic. 


**Return**: The found P2P Topic ID. 

This function finds a topic with the provided name by calling the corresponding Go function.


### function p2p_find_topicn

```cpp
P2PTopic p2p_find_topicn(
    const char * name,
    int nameSize
)
```

Finds a topic with the provided name limiting the string's size. 

**Parameters**: 

  * **name** The name of the topic. 
  * **nameSize** The size of the name. 


**Return**: The found P2P Topic ID. 

This function finds a topic with the provided name and size by calling the corresponding Go function.


### function p2p_topic_name

```cpp
char * p2p_topic_name(
    P2PTopic topicID
)
```

Returns the name of the specified P2P topic. 

**Parameters**: 

  * **topicID** The P2P Topic ID. 


**Return**: The name of the P2P topic. 

**Note**: The returned string is heap generated and must be freed by the caller 

This function returns the name of the specified P2P topic by calling the corresponding Go function.


### function p2p_leave_topic

```cpp
bool p2p_leave_topic(
    P2PTopic id
)
```

Leaves the specified P2P topic. 

**Parameters**: 

  * **topicID** The P2P topic ID to leave. 


**Return**: True if successfully left the topic, false otherwise. 

This function leaves the specified P2P topic by calling the corresponding Go function.


### function p2p_broadcast_message

```cpp
bool p2p_broadcast_message(
    const char * message,
    P2PTopic topicID
)
```

Broadcasts a message to the specified P2P topic with the provided message. 

**Parameters**: 

  * **message** The message to broadcast. 
  * **topicID** The P2P topic ID to broadcast the message to. 


**Return**: True if the message was successfully broadcasted, false otherwise. 

This function broadcasts a message to the specified P2P topic with the provided message by calling the corresponding Go function.


### function p2p_broadcast_messagen

```cpp
bool p2p_broadcast_messagen(
    const char * message,
    int messageSize,
    P2PTopic topicID
)
```

Broadcasts a message to the specified P2P topic with the provided message limited to size. 

**Parameters**: 

  * **message** The message to broadcast. 
  * **messageSize** The size of the message. 
  * **topicID** The P2P topic ID to broadcast the message to. 


**Return**: True if the message was successfully broadcasted, false otherwise. 

This function broadcasts a message to the specified P2P topic with the provided message and size by calling the corresponding Go function.


### function p2p_set_message_callback

```cpp
void p2p_set_message_callback(
    P2PMsgCallback callback
)
```

Sets the message callback function for P2P network. 

**Parameters**: 

  * **callback** The message callback function to set. 


**Note**: the data passed to the callback is freed as soon as this returns... if you need it to stick around longer you must copy it! 

This function sets the message callback function for P2P network. It bridges the provided callback function from C to Go.


### function p2p_set_peer_connected_callback

```cpp
void p2p_set_peer_connected_callback(
    P2PPeerCallback callback
)
```

Sets the peer connected callback function for P2P network. 

**Parameters**: 

  * **callback** The peer connected callback function to set. 


**Note**: the data passed to the callback is freed as soon as this returns... if you need it to stick around longer you must copy it! 

This function sets the peer connected callback function for P2P network. It bridges the provided callback function from C to Go.


### function p2p_set_peer_disconnected_callback

```cpp
void p2p_set_peer_disconnected_callback(
    P2PPeerCallback callback
)
```

Sets the peer disconnected callback function for P2P network. 

**Parameters**: 

  * **callback** The peer disconnected callback function to set. 


**Note**: the data passed to the callback is freed as soon as this returns... if you need it to stick around longer you must copy it! 

This function sets the peer disconnected callback function for P2P network. It bridges the provided callback function from C to Go.


### function p2p_set_topic_subscribed_callback

```cpp
void p2p_set_topic_subscribed_callback(
    P2PTopicCallback callback
)
```

Sets the topic subscribed callback function for P2P network. 

**Parameters**: 

  * **callback** The topic subscribed callback function to set. 


This function sets the topic subscribed callback function for P2P network. It bridges the provided callback function from C to Go.


### function p2p_set_topic_unsubscribed_callback

```cpp
void p2p_set_topic_unsubscribed_callback(
    P2PTopicCallback callback
)
```

Sets the topic unsubscribed callback function for P2P network. 

**Parameters**: 

  * **callback** The topic unsubscribed callback function to set. 


This function sets the topic unsubscribed callback function for P2P network. It bridges the provided callback function from C to Go.


### function p2p_set_connected_callback

```cpp
void p2p_set_connected_callback(
    P2PVoidCallback callback
)
```

Sets the connected callback function for P2P network. 

**Parameters**: 

  * **callback** The connected callback function to set. 


This function sets the connected callback function for P2P network. It bridges the provided callback function from C to Go.


### function p2p_set_disconnected_callback

```cpp
void p2p_set_disconnected_callback(
    P2PVoidCallback callback
)
```

Sets the disconnected callback function for P2P network. 

**Parameters**: 

  * **callback** The disconnected callback function to set. 


This function sets the disconnected callback function for P2P network. It bridges the provided callback function from C to Go.




## Source code

```cpp
#ifndef SIMPLE_P2P_NETWORKING_H
#define SIMPLE_P2P_NETWORKING_H

#ifdef __cplusplus
extern "C" {
#else
    #include <stdbool.h>
#endif

typedef struct {
    char* from;             
    char* data;             
    char* seqno;            
    char* topic;            
    char* signature;        
    char* key;              
    char* id;               
    char* received_from;    
} P2PMessage;

typedef int P2PTopic;


// Definitions of the callback types used by the callback functions
typedef bool (*P2PMsgCallback)(P2PMessage*);
typedef bool (*P2PVoidCallback)();
typedef bool (*P2PPeerCallback)(char*);
typedef bool (*P2PTopicCallback)(P2PTopic);


typedef struct {
    char* data;
    int size;
} P2PKey;


P2PKey p2p_generate_key();

P2PKey p2p_null_key();


typedef struct {
    const char* listenAddress;          
    long long listenAddressSize;        
    const char* discoveryTopic;         
    long long discoveryTopicSize;       
    P2PKey identity;                    
    double connectionTimeout;           
    bool verbose;                       
} P2PInitializationArguments;

P2PInitializationArguments p2p_default_initialize_args();

P2PInitializationArguments p2p_initialize_args_from_strings(const char* listenAddress, const char* discoveryTopic, P2PKey identity, double connectionTimeout, bool verbose);

P2PTopic p2p_initialize(P2PInitializationArguments args);

void p2p_shutdown();

char* p2p_local_id();

P2PTopic p2p_subscribe_to_topic(const char* name);

P2PTopic p2p_subscribe_to_topicn(const char* name, int nameSize);

P2PTopic p2p_find_topic(const char* name);

P2PTopic p2p_find_topicn(const char* name, int nameSize);

char* p2p_topic_name(P2PTopic topicID);

bool p2p_leave_topic(P2PTopic id);

bool p2p_broadcast_message(const char* message, P2PTopic topicID);

bool p2p_broadcast_messagen(const char* message, int messageSize, P2PTopic topicID);



// Callback Setters



void p2p_set_message_callback(P2PMsgCallback callback);

void p2p_set_peer_connected_callback(P2PPeerCallback callback);

void p2p_set_peer_disconnected_callback(P2PPeerCallback callback);

void p2p_set_topic_subscribed_callback(P2PTopicCallback callback);

void p2p_set_topic_unsubscribed_callback(P2PTopicCallback callback);

void p2p_set_connected_callback(P2PVoidCallback callback);

void p2p_set_disconnected_callback(P2PVoidCallback callback);

#ifdef __cplusplus
} // extern "C"
#endif

#endif // SIMPLE_P2P_NETWORKING_H
```