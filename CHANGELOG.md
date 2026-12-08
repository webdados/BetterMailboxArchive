# Changelog

## 0.6 - 2026-12-08

* AI assistants using the Webdados MCP Connector can move conversations out of an archived mailbox, as people can in FreeScout

## 0.5 - 2026-11-23

* Fixed notes not being saved on a mailbox with sending turned off

## 0.4 - 2026-11-23

* The "Send emails" switch is now on each mailbox's Sending Emails page, next to the settings it turns off
* A mailbox with sending turned off now shows as not sending: Sending Emails is marked in the menu, Send Test says why it is blocked, and New Conversation is gone
* Requires FreeScout 1.8.252 or newer

## 0.3 - 2026-11-17

* Works with the Webdados MCP Connector: AI assistants connected to FreeScout through it follow this module's rules. Mailboxes hidden from administrators stay hidden from them, archived mailboxes stay read only, nothing is sent from a mailbox with sending turned off, and the assistant is told whether each mailbox sends

## 0.2.1 - 2026-09-22

* Fixed the module icon showing as a broken image in Manage > Modules until the module is activated

## 0.2 - 2026-09-19

* New "Hide from administrators too" option, which appears once a mailbox is archived and is off by default. With it on, the mailbox disappears for administrators as well: no conversations, no search results, nowhere in the menus. Only its settings pages stay reachable, and it is marked "Hidden" in Manage > Mailboxes, so you can always turn it back off
* The "Fetch emails" and "Send emails" switches now sit right below the "Archived" switch, instead of above it
* Fixed every page failing to load for staff who are not administrators, when they had access to exactly two mailboxes and one of them was archived
* Fixed the "Fetch emails" and "Send emails" switches not disappearing when the mailbox was archived, and the mailbox address not being shown as read-only while it is released
* Fixed archived mailboxes not being fully read only: the assignee and status controls are now gone from their conversations, and from the bulk actions in their conversation list
* Fixed turning fetching off making FreeScout flag the mailbox as badly configured, with an unexplained lightning bolt next to its name, a greyed out dashboard card and no folder counts. A mailbox that really is missing its settings still gets flagged
* Fixed the mailbox settings button being left with a square, border-less right edge when the "New conversation" button is hidden

## 0.1 - 2026-09-19

* First version
