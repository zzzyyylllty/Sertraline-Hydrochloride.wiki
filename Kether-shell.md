The [Kether Script](kether.tabooproject.org) was created by Mr. izzel.

It can be used to execute instructions, modify data, game modes, parse Placeholder API, etc.

Let's start learning!

[Kether Script List](kether.tabooproject.org/list.html)

[Another Kether Script List](https://8aka-team.github.io/TabooLib-guide/kether-list)


You can use `/depazapi eval <script>` to eval Kether, ex: `/depazapi eval tell "Hello World"`

for all my plugin you can use `/chotenapi eval <script>`.

# Another Wiki

[https://github.com/zzzyyylllty/ChoTenChat/wiki/Kether](https://github.com/zzzyyylllty/ChoTenChat/wiki/Kether)

# DepazItems/Sertraline's Shells

* `depaz consume` (Item amount -1/consume 1 item)
* `depaz printitem` (Required debug mode)

## Item Kether

You may use `<kether:xxx>` in item anywhere.

1.1.4+ please use `{{ }}` .

![QQ_1745414616475](https://github.com/user-attachments/assets/8b79cb6a-8a8f-44fa-b823-5bb3b7b49cec)

# Basic

## Tell

Tell a message to sender, isn't it simple?

> tell {action} | send {action} | message {action}

Let's try and see:

> /sertraline api eval tell "Hello World!"

![QQ_1745743456200](https://github.com/user-attachments/assets/f24a67d9-94d4-4b2c-aaa5-6e60e422c5fe)

## Papi

Solve papi from a string

> papi {action} | placeholder {action}

Let's try it:

> /sertraline api eval papi "Name: %player_name%"

![QQ_1745743618479](https://github.com/user-attachments/assets/379b52b1-1bf1-4d91-93cc-f8ef21d75af3)

## Link Together

Let's put it together...

> /sertraline api eval tell papi "%player_name% Love ChoTenChan"

![QQ_1745743690748](https://github.com/user-attachments/assets/42f0efc5-b1a9-4d74-9631-cced1a215502)

## Command

run a command.

> command {action} [as (console|player|op)]

Let us try it:

> /sertraline api eval command papi "say %player_name%,Hello!" as console

![QQ_1745743890601](https://github.com/user-attachments/assets/7a70c8d6-0d47-4ca0-950b-43d6b05139b1)

## Sender

return kether executer.

> /sertraline api eval sender

![QQ_1745744040619](https://github.com/user-attachments/assets/9a375b17-9cf2-4f61-baca-8d9c99c8fbff)

## Inline

run a kether in string.

> inline {action} | function {action}

> /sertraline api eval tell inline "my name is {{ sender }}"

![QQ_1745744115502](https://github.com/user-attachments/assets/b2714717-e9aa-4a69-b334-cd37f555837a)
