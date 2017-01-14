# Implementations

## systemd

The pmdclock agent can be managed by systemd, this make it easy to use the command without start the agent by hand.

First, install pmdclock globaly:

    $ sudo npm install -g pmdclock

We need to create, if don't exists, the user space container for units:

    $ mkdir -p ~/.local/share/systemd/user

Now need the [unit file](https://gist.github.com/exos/9b19706426299a37b7c848ee7656fab9), we can download it:

    $ curl https://gist.githubusercontent.com/exos/9b19706426299a37b7c848ee7656fab9/raw/a3c3f8b3d3bf0628cec0690d28da24693637bd5c/pmdclock-agent.service > ~/.local/share/systemd/user/pmdclock-agent.service

Now, we can check if the service is visible by systemd:

    systemctl --user status pmdclock-agent
    ● pmdclock-agent.service - Agent for pmdclock
       Loaded: loaded (/home/exos/.local/share/systemd/user/pmdclock-agent.service; disabled; vendor preset: enabled)
       Active: inactive (dead)

Now we can test it:

    $ systemctl --user start pmdclock-agent
    $ systemctl --user status pmdclock-agent
    ● pmdclock-agent.service - Agent for pmdclock
    Loaded: loaded (/home/you/.local/share/systemd/user/pmdclock-agent.service; disabled; vendor preset: enabled)
    Active: active (running) since Sat 2017-01-14 02:52:12 ART; 3s ago
    Main PID: 7613 (pmdclock-agent)
    CGroup: /user.slice/user-1000.slice/user@1000.service/pmdclock-agent.service
            └─7613 pmdclock-agent

    ene 14 02:52:12 your_machine systemd[2619]: Started Agent for pmdclock.
    ene 14 02:52:12 your_machine pmdclock[7613]: Starting agent
    $ pmdclock list
    Not tasks finished

If all are working, enable service for automaticly start

    $ systemctl --user enable pmdclock-agent
    Created symlink /home/you/.config/systemd/user/multi-user.target.wants/pmdclock-agent.service → /home/you/.local/share/systemd/user/pmdclock-agent.service