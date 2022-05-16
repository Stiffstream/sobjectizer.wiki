This page describes changes and new features of v.5.7.4.

# It's possible to set a custom MPSC mbox as the direct mbox for an agent

Every agent receives own MPSC mbox called *direct mbox*. That is mbox returned by `agent_t::so_direct_mbox()` method. The type of that mbox is hidden from a user, it's only known that it's MPSC mbox.

Since v.5.7.4 it's possible to set a custom MPSC mbox as the direct mbox for an agent. It means that a user can implement own MPSC mbox with custom logic and then use such an mbox as the direct mbox for an agent. For, example, such mbox can prohibit sending of some types of messages or redirects some messages to another destinations.

# Delivery filters can now be used with MPSC mboxes


