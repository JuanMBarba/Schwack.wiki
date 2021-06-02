# Frontend Routes

## Logged Out Routes:

- `/`
    - `Splash`
- `/login`
    - `SessionForm`
- `/signup`
    - `SessionForm`

## Logged In Routes:
- `/`
    - `ChannelSidebar`
        - `ChannelList`
            - `ChannelListItem`
        - `DMChannelList`
            - `DMChannelListItem`
    - The sidebar on the left will be displayed
        - This includes a Channel List and a DM Channel List
    - If this is the exact route, the user will be redirected
        - The current user's first channel on their channel list will be the destination
- `/channel/:channelId`
    - `ChannelComponent`
        - `MessageList`
            - `MessageListItem`
    - The given channel will be displayed
        - This includes all the messages in the channel
    - This channel can also be a DM channel
        - Will be styled slightly differently from a regular channel

