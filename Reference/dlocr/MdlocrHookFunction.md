---
doctype: Reference
module: dlocr
function: MdlocrHookFunction
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / dlocr / MdlocrHookFunction"
json_schema: 1
---

# MdlocrHookFunction

| Board | Supported |
| --- | --- |
| Clarity UHD | Yes |
| Concord PoE | No |
| GenTL | Yes |
| GevIQ | Yes |
| GigE Vision | Yes |
| Host System | Yes |
| Indio | No |
| Octo | Yes |
| Radient eV-CL | Yes |
| Rapixo CL | Yes |
| Rapixo CoF | Yes |
| Rapixo CXP | Yes |
| USB3 Vision | Yes |
| V4L2 | Yes |

> Hook a function to an event that occurs using a Deep Learning OCR fine-tuning context.

## Syntax

```c
void MdlocrHookFunction(
    AIL_ID                      ContextDlocrId,  //in
    AIL_INT64                   HookType,        //in
    AIL_DLOCR_HOOK_FUNCTION_PTR HookHandlerPtr,  //in
    void *                      UserDataPtr      //in-out
)
```

## Description

This function allows you to attach or detach a user-defined function to a Deep Learning OCR fine-tuning event. Once a hook-handler function is defined and hooked to an event, it is automatically called when the event occurs.

You can hook more than one function to an event by making separate calls to [`MdlocrHookFunction`](../../Reference/dlocr/MdlocrHookFunction.md) for each function that you want to hook. Aurora Imaging Library automatically chains and keeps an internal list of all these hooked functions. When a function is hooked, this new function is added to the end of the list. When the event happens, all user-defined functions in the list will be executed in the same order that they were hooked to the event. You can also remove any function from the list; in this case, Aurora Imaging Library preserves the order of the remaining functions in the list.

You can obtain information concerning the event, using [`MdlocrGetHookInfo`](../../Reference/dlocr/MdlocrGetHookInfo.md), and take appropriate action before returning control to the application.

## Parameters

### `ContextDlocrId` *(in, AIL_ID)*

Specifies the identifier of the Deep Learning OCR fine-tuning context onto which to attach a hook-handler. Set this parameter to one of the following values.

### `HookType` *(in, AIL_INT64)*

Specifies the event type. Set this parameter to one of the following values.

*For specifying the event type*

| Value | Description |
| --- | --- |
| `M_FINETUNE_PROGRESS` | Calls the hook-handler function each time progress is made during an [`MdlocrFinetune`](../../Reference/dlocr/MdlocrFinetune.md) operation. |

*For the HookType parameter*

> **Usage:** You can add the following value to the above-mentioned value to set whether to detach the hook-handler function.

| Value | Description |
| --- | --- |
| `M_UNHOOK` | Unhooks the specified function if hooked to the specified event. When you use [`M_UNHOOK`](../../Reference/dlocr/MdlocrHookFunction.md), you must provide the same values for all the parameters as when you originally hooked the function. |

### `HookHandlerPtr` *(in, AIL_DLOCR_HOOK_FUNCTION_PTR)*

Specifies the address of the function that should be called when an event occurs.

The hook-handler function, pointed to by [`HookHandlerPtr`](../../Reference/dlocr/MdlocrHookFunction.md), must be declared as follows:

```c
AIL_INT MFTYPE HookHandler( AIL_INT HookType, AIL_ID EventId, void *UserDataPtr )
```

| Parameter | Description |
| --- | --- |
| `HookType` | Specifies the type of event that generated the call. |
| `EventId` | Event identifier to pass to [`MdlocrGetHookInfo`](../../Reference/dlocr/MdlocrGetHookInfo.md) when inquiring about the hooked event. |
| `UserDataPtr` | User data pointer that was passed to the UserDataPtr parameter of [`MdlocrHookFunction`](../../Reference/dlocr/MdlocrHookFunction.md). |

Upon successful completion, the hook-handler function should return `M_NULL`. Note, _MFTYPE_ and _AIL_DLOCR_HOOK_FUNCTION_PTR_ are reserved Aurora Imaging Library predefined types for functions and data pointers, respectively.

### `UserDataPtr` *(in-out, *void)*

Specifies the address of the user data that you want to make available to the hook-handler function. This address is passed to the hook-handler function, through its [`UserDataPtr`](../../Reference/dlocr/MdlocrHookFunction.md) parameter, when the specified event occurs. Set this parameter to `M_NULL` if user data is not required.
