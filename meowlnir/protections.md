# Protections

Meowlnir has a variety of "protections", which offer a lightweight form of
automatic moderation. Protections are configured in the management room, in
the same place as [protected rooms](./bot-config.md#protecting-rooms).
They are applied to every protected room, and will apply to every user
apart from those who are able to create new policies in the applicable
management room.

When the policy server is in use, these protections can be used to prevent
events being sent in the first place. This does not replace the baseline
behaviour, so servers that don't respect the policy server will have flagged
events actioned when Meowlnir becomes aware of them.

To get started with protections, you need to put them in the protections map
in the protected rooms configuration event. For example:

```json5
{
    "rooms": [/*...*/],
    "skip_acl": [/*...*/],
    "protections": {
        "protection_name": {
            /* protection-specific configuration*/
        }
    }
}
```

## Usage warnings

### False positives

When deploying automatic moderation, false positives are expected, and can be
very common when abundant care is not taken when tweaking parameters.
Meowlnir's protections are contextless, meaning at execution time they are
rarely "aware" of any data other than the event being checked. A great example
of this is the "bad words" protection: a word that would normally be banned may
be acceptable in a contextually relevant scenario, but Meowlnir will not know
that, and will reject it anyway.

**Protections are not a replacement for manual moderation**. They should buy
you time to bring a human into the loop, not remove the human in the loop.

### Time travel

It is important to remember that time isn't usually real. When creating events,
homeservers decide what the timestamp on those events is - if a homeserver's
system clock is behind or ahead, the timestamp it uses might be off by a margin.

Furthermore, Matrix is "eventually consistent". In short, this means that all
events should *eventually* make their way to everyone in a room. Unfortunately,
this comes with the downside that events sent weeks ago may only arrive to
Meowlnir a week later. Meowlnir has no way of knowing if that late-arriving
event is *actually* just late, or if a server has maliciously backdated it.

Meowlnir generally errs on the side of caution, choosing to trust its own
local time if the event's time seems to have drifted too far.

If you're using the policy server and running Meowlnir on Synapse, you can
invent time by running `!policyserver presign {room ID or alias}`.
This instructs Meowlnir to check every event in the room at the time this
command is run, attaching a signature to it if it would be allowed now.
Since homeservers ask the policy server for a signature when creating an event,
Meowlnir will already know if an event existed, and can be confident that
an event isn't simply arriving late.

Still, it is not recommended to use protections marked "dangerous" if you are
protecting federated rooms unless you are actively under attack.

## Available protections

### Anti-flooding

Name: `anti_flooding`

> [!WARNING]
> This protection is "dangerous", because suboptimal federation conditions can
> trigger false-positives reliably.
>
> It is additionally really easy to be triggered by bots, users adding reactions,
> or users readacting their own events in bulk.

"Anti flooding" throttles the number of messages a member can send before they
are blocked and eventually removed from the room.
This is similar to the [Max join rate](#max-join-rate) protection, except it
applies to all events instead of just memberships.

This protection takes the same configuration as [Max join rate](#max-join-rate).

### Bad display names

Name: `bad_displaynames`

This protection runs the same checks as [Bad words](#bad-words), but the
input text is users' display names. It is executed only against membership
events, which means it runs when users are invited, join the room, or update
their profile.

Offending users are kicked from the relevant room.

This protection takes the same configuration as [Bad words](#bad-words).

### Bad words

Name: `bad_words`

"Bad words" is a protection that matches a regex string (Go-flavoured) against
all incoming messages. It will check every pattern against both the
unformatted (plain text) and formatted body (if supplied).
You can use <https://regex101.com/> to test out your regexes.
Make sure to select the "Golang" flavor.
All regexes are automatically lowercased, so that matches are also
case-insensitive.

Example:

```json5
{
    "bad_words": {
        "patterns": [
            // redact any message matching exactly "really bad sentence"
            "^really bad sentence$",
            // redact any message containing a http/s link
            "https?://.+",
            // redact any message containing the word "test" (including "footestfoo")
            "test"
        ]
    }
}
```

### Insecure registration

Name: `insecure_registration`

"Insecure registration" checks a member's homeserver for registration
requirements when they join or are invited.
If the homeserver the target user resides on does not have any
registration challenges, and does not use an external authentication provider
via SSO/OIDC (such as MAS), they are kicked/disinvited and the management
room is notified.

In order to prevent hammering popular servers, check results are cached for
5 minutes (for insecure servers) or an hour (for secure servers).

If a server is unreachable when being checked, this is treated with fail-open,
meaning the server is assumed to be secure (since that’s the case usually).
This can be inverted by setting `fail_closed` to `true`, but that should
only be done in an emergency.

Example:

```jsonc
{
    "insecure_registration": {
        "fail_closed": false  // can be omitted entirely
    }
}
```

### Max join rate

Name: `join_rate`

> [!WARNING]
> This protection is "dangerous", because suboptimal federation conditions can
> trigger false-positives reliably.

"Max join rate" is a new protection that throttles how many users can join or
be invited to protected rooms before further members are kicked.
This allows you to, for example, restrict your room to 10 joins a minute,
preventing raiding.

Note that unlike similar protections offered by Draupnir and Mjolnir, this
protection does not automatically change your join rules.
Changing join rules in the middle of high activity in a room - such as during
a spam wave or high join volume - has been proven to cause netsplits and
later state resets.
Instead, this protection will simply kick users who join over the threshold,
the downside being they can simply rejoin in the future.
Alerts are still sent to the management room so that human moderators are still
notified and can react appropriately if required.

Example:

```jsonc
{
    "max_mentions": {
        // how many `invite` or `join` memberships are allowed to happen before
        // kicks start being issued
        "limit": 10,
        // The time period in which to count new events.
        // Unlike max_mentions, this is a static window - if join A happens at epoch,
        // and join B happens 30 seconds later, they're under the same `limit` bucket,
        // but if join C happens 61 seconds after join A, they're under two
        // different counts.
        "per": 60,
        // optional (defaults to false); if true, Meowlnir will never trust the timestamp
        // on an event, only using the local time.
        "dont_trust_server": false
    }
}
```

### Max mentions

Name: `max_mentions`

> [!WARNING]
> This protection is "dangerous", because suboptimal federation conditions can
> trigger false-positives reliably.

"Max mentions" allows you to limit how many limits a user can send before they
are removed from the room.

Max Mentions is a dual-operation protection, which will first redact offending
messages, including a reason for the offender’s client to display informing
them that their messages have contained too many mentions, and to slow down.
If the offender continues issuing new mentions, it will ban them from the room
(WITHOUT creating a new policy, so the ban will not propagate).
This reduces false positives by making sure that users can be made aware that
they may be removed from the room should the offending behaviour continue.

Example:

```json5
{
    "max_mentions": {
        // how many mentions are allowed in the given timeframe before blocks
        // start being handed out
        "limit": 10,
        // the cooldown (in seconds) for mentions. 
        // If 10 mentions are sent in 10 seconds, redactions are issued. 
        // If no mentions are sent for 10 seconds after the first trigger,
        // the timer (and counter) is reset.
        "per": 10,
        // optional, defines how many additional mentions can be
        // sent over the <limit> before a ban is issued. 
        // If 0, the default, bans are issued immediately upon hitting the threshold.
        // 3 will allow 13 mentions before a ban.
        "max_infractions": 3,
        // optional (defaults to false); if true, Meowlnir will never trust the timestamp
        // on an event, only using the local time.
        "dont_trust_server": false,
        // optional (defaults to false); if true, Meowlnir will require that all message
        // events contain at least an empty `m.mentions` object. This prevents
        // older servers or clients evaluating events without such an object as mentioning
        // anyone.
        // May break old clients, and webhooks.
        "must_have_mentions": false
    }
}
```

### No media

Name: `no_media`

"No media" is a protection that prevents media from being sent in
protected rooms. It can be configured to redact images, videos, files,
audio messages, stickers, unknown message types, and custom emoji reactions.
By default, the first 6 will automatically be blocked, you must explicitly
enable redacting custom reactions.

Example:

```jsonc
{
    "no_media": {
        // Allow image messages and reactions
        "allow_images": false,
        // Allow video messages
        "allow_videos": false,
        // Allow audio/voice messages
        "allow_audio": false,
        // Allow file messages, such as PDFs and TXTs
        "allow_files": false,
        // Allow sticker messages. You generally want this to match allow_images.
        "allow_stickers": false,
        // Explicitly forbid custom reactions
        "deny_custom_reactions": false,
        // Explicitly forbid "inline images" (which are typically custom emojis)
        "deny_inline_images": false,
        // A list of user IDs that are immune to this protection.
        // This can be used to allowlist sending media for non-admin users.
        "ignore_users": ["@alice:example.com"],
        // Explicitly allow unrecognised message types.
        // Unrecognised message types are typically not part of the Matrix spec,
        // which means client support may be sparse and consequently could
        // be used to send events moderators can't see, or potentially new
        // kinds of media Meowlnir doesn't know about yet.
        "ignore_unsafe": false
    }
}
```

### Well-formed event

Name: `well_formed_event`

This functions makes sure that events being sent are properly well-formed
according to the Matrix specification. If Meowlnir is unable to parse an
event, it is blocked, as it may cause bugs in some clients.

This protection takes no configuration, so you can set it up by just inserting
`{"well_formed_event": {}}` in your protections map.
Or, run `!toggleprotection well_formed_event`.
