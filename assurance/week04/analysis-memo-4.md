# Analysis Memo 4

CPS 5981 01, Week 04, 10 points, two pages maximum

## The access decision

The Juice Shop container used in these labs must only accept connections from the machine it runs on.
It is started with `-p 127.0.0.1:3000:3000`, so the only way to reach it is through an SSH port
forward. This rule matters beyond Lab 2: WAIVER-01 in Lab 3 accepts the risk of floods from many
addresses only because this binding keeps every outside client away.

## How it is enforced today

Only by my memory. The start command is not saved anywhere: there is no script, no compose file and
no note with it. Each time the container is started, the binding is correct only if I remember to
type `127.0.0.1:` in front of the port. Nothing checks it afterwards.

## Why a firewall would not cover it

It is easy to assume a firewall on the machine would protect port 3000 either way. With Docker it
does not. Docker writes its own firewall rules for published ports, and those rules are checked
before the machine's own firewall rules. If the container were started with `-p 3000:3000` instead,
Docker would open the port to outside traffic and the usual firewall would not stop it. The
`127.0.0.1` in the command is the only real control, and it lives in one person's habit.

## What happens in my absence

If someone else needed to restart Juice Shop, they would most likely copy the command from the Juice
Shop documentation, which publishes the port on every address. The shop would start and work
normally, so nothing would look wrong. The waiver in Lab 3 would stop being true without anyone
deciding that, and the first sign could be traffic from outside.

## What would have to exist for it to survive my absence

1. **The command written down where it is used.** A compose file kept in the repository, with
   `127.0.0.1:3000:3000` in it, so starting the shop the normal way starts it safely.
2. **A check that fails loudly.** One command run after every start, such as
   `ss -ltn | grep ':3000'`, that must show `127.0.0.1:3000` and nothing else. If it shows
   `0.0.0.0:3000`, the container is stopped. This turns the habit into a test that can fail.
3. **A firewall rule that Docker cannot skip.** A rule in Docker's `DOCKER-USER` chain that drops
   outside traffic to port 3000, so a wrong command is blocked even if the check is missed.
4. **A second person who knows.** A short note in the lab README naming the rule and the reason,
   so the knowledge is not only in my head.

## What it would cost

The compose file and the README note take minutes. The check takes one line but only works if
someone runs it, so on its own it moves the habit rather than removing it. The `DOCKER-USER` rule is
the only part that works when everyone forgets, and it is also the part most likely to be broken
by a later Docker or firewall change, so it needs its own test.

## What I am not sure about

I did not test the Docker firewall bypass myself. It is documented Docker behavior, but I have not
confirmed it by starting the container on all addresses and connecting from outside. That test would
settle it, and it should be done with the container holding no real data.