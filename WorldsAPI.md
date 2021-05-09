# Intro to WorldsAPI

## Infrastructure

The WorldsAPI is setup with the children having the DynamicSpaces, so you'll need to define each child in-order to use functions. Personally, I like to define the NeosXSWorldsAPI slot, then use the `Find Child by Name` node.

## Dependencies

NeosXSWorldsAPI is reliant off the UserLib. It is a LogiX Library that can get all the users of a session without relying on User Join or User Leave nodes. This means you could iterate through all the players of a session you just joined.

## How to use Functions

Each slot that has a function will contain a `DynamicValueVariable<bool>` and something that sounds like an action. For example, Send would send the message. To activate a function, use a `Set Dynamic Variable<bool>` and set the Slot to the slot that contains the function, and set the Function name to `true`.

## List of Children and their Values/Functions

### Broadcast

#### Function: Send

The Send function will broadcast an XS Notification to *all users* who have NeosXSAPI installed to their avatar.

#### Parameter: Title<string>

The title of the Notification; text that appears at the top. *This must be set before Send if fired!*

#### Parameter: Content<string>

The content that the Notification contains; the text that appears at the center. *This must be set before Send if fired!*

#### Extra Note

Users cache the last sent Broadcast in their own Title and Content variables. Please read the section on **UserCheck** for more information.

### UserMessage

#### Function: Send

The Send function will send a Notification to the TargetUser defined (see below) if NeosXS can find their NeosXSAPI.

#### Parameter: TargetUser<User>

The user to send a message to. Use **UserCheck** to see if a User has NeosXSAPI installed to their avatar.

#### Parameter: Title<string>

The title of the Notification; text that appears at the top. *This must be set before Send if fired!*

#### Parameter: Content<string>

The content that the Notification contains; the text that appears at the center. *This must be set before Send if fired!*

#### Extra Note

Users cache the last sent Broadcast in their own Title and Content variables. Please read the section on **UserCheck** for more information.

### UserCheck

#### Parameter: TargetUser<User>

The user to run all returns for.

#### Return: HasNeosXSAPI<bool>

A bool to verify that NeosXSWorldAPI can find their NeosXSAPI.

#### Return: NeosXSAPISlot<Slot>

The TargetUser's NeosXSAPI Slot.

#### Note on Caching

All users will cache the last Title and Message they receive, there is a way to "fix" this though. First, get their NeosXSAPI Slot using UserCheck, then get a child by the name of `CustomEvent`. This slot will be our Dynamic Variable Container. Use a `Write Dynamic Variable<string>` and write null to both `Title` and `Content`. Be careful though, if you set this *before* the message is sent, the Notification will read as empty, a Delay for a second might be helpful.