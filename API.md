# Overview


# Events

## Flag checks

* Add FlagCheckEvent. This event is fired before a flag is checked. It can be canceled and in the progress can be used
  to cancel the flag check entirely.
* Add FlagCheckResult as an event. This event is fired after a flag check. It can be used to manipulate the
  outcome of the flag check. This event cannot be canceled.

## Region events

* Create region event
* Delete region event
* Update region event
