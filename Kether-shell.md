The [Kether Script](kether.tabooproject.org) was created by Mr. izzel.

It can be used to execute instructions, modify data, game modes, parse Placeholder API, etc.

Let's start learning!

[Kether Script List](kether.tabooproject.org/list.html)

You can use `/depazapi eval <script>` to eval Kether, ex: `/depazapi eval tell "Hello World"`

for all my plugin you can use `/chotenapi eval <script>`.

# Wiki Moved

[https://github.com/zzzyyylllty/ChoTenChat/wiki/Kether](https://github.com/zzzyyylllty/ChoTenChat/wiki/Kether)

# DepazItems/Sertraline's Shells

* `depaz consume` (Item amount -1/consume 1 item)
* `depaz printitem` (Required debug mode)

# Examples

> command papi "say Hello,%player_name%" as op
>
> command papi "money give %player_name% 1000" as console
>
> tell color papi "&6Hello,%player_name%"
>
> if check papi "%player_health%" >= 20 then tell "You are healthy" else tell "you are unhealthy"
> 
> if any [ check 1 == 1 check 2 == 1 ] then tell "1 == 1 OR 2 == 1"
> 
> if all [ check 1 == 1 check 2 == 2 ] then tell "1 == 1 AND 2 == 2"

## Inline Kether

You may use `<kether:xxx>` in item anywhere.

![QQ_1745414616475](https://github.com/user-attachments/assets/8b79cb6a-8a8f-44fa-b823-5bb3b7b49cec)

