---
title: Transcription View
layout: wiki
---

This view shows annotations of a same type as a single text: the
annotation contents are concatenated to generate a text, with
customizable separators. The main use of this view is to show a set of
annotations corresponding to a dialog in order to find and localize an
annotation in the text. The view is synchronized with the player: if an
annotation is playing, its content will be highlighted in the text.

![The transcription view](images/TranscriptionView.png "The transcription view")

Clicking in the text will also highlight the matching annotation. From
there, a right-click will give access to the generic contextual menu of
the annotation, and to the possibility to play the annotation.

Note: the transcription window uses in fact a TALES expression to know
the source annotations.
