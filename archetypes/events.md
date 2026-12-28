---
title: "{{ replace .Name "-" " " | title }}"
type: "event"
date: {{ .Date }}
# Eintägig: eventdate. Mehrtägig: stattdessen eventdatestart und eventdateend.
eventdate: {{ now.Format "2006-01-02" }}
# Uhrzeit ist optional, immer in Anführungszeichen
# eventtime: "17:00"
# eventtimeend: "20:00"
location: ""
link: ""
tags: []
---
