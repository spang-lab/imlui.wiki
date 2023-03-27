# Layout

IMLUI's UI is build from 4 main components: a [Navbar](#navbar), a [Tabset](#tabset), a [Breadcrumbbar](#breadcrumbbar) and a [Footer](#footer). Those components are arranged in the following structure:

<a href="img/UI_Layout.excalidraw.svg"><img src="img/UI_Layout.excalidraw.svg" height="200px"></a>

The Tabset contains all [Tabs](#tab) that exist in IMLUI, however, by default only the [Home Tab](#home) is visible. Both, Navbar and Footer contain links, which, whenever clicked, hide the currently displayed Tab and instead make the linked Tab visible. Whenever a new Tab becomes visible, the Breadcrumbbar is updated automatically, to reflect the current position of the active element in the Navbar.

## Tabset

🛠️TODO

## Navbar

🛠️TODO

## Breadcrumbbar

🛠️TODO

## Footer

🛠️TODO

## Tab

🛠️TODO

### Home

Ideas for Home Tab Content:

1. Carousel of DLBCL, machine learning, etc. and overlay text "Predict, Compare, Explain - use machine learning methods to make prediction for DLBLC. Accompanied with intuitive visualizations and explanations". Figure caption should contain links to "Predict", "Compare", "Explain".
2. Page Header with
   1. a tagline (h1): "Making machine learning interpretable"
   2. a welcome blurb (h2), i.e., a terse description of the site, displayed in a prominent block on the Home page: "imlui provides a graphical user interface to apply and explain machine learning methods to diffuse large b-cell (DLBCL) data"
   3. learn more content, i.e., multiple images or videos with short texts like
      1. VID: "Short introduction video explaining how to get the most out of the IML UI for DLBCL."
      2. IMG: "Multiple models on the same set of samples."
      3. IMG: "New samples. Choose from more than 15 different models published from 1998-2022."

# Principles

There is one guiding principle, directly taken from [Krug, 2014](References#krug-2014), that was used while designing the user interface provided by IMLUI, which is

*The webapp should be self-explanatory and intuitive to use, i.e. users should understand the purpose of the app and each component in it without having to think about it.*

This single principle can be refined into a set of more specialized, directly applicable princpls, wich are stated in section [Krug Principles](#krug-principles):

## Krug Principles

All principles stated below are inspired by the book "Don't make me think" from [Krug, 2014](References#krug-2014). A selection of particularly interesting statements is listed additionally as direct quotes in section [Krug Quotes](#krug-quotes).

1. Elements should use standardized appearances whenever possible
2. Names should be simple and concise
3. Clarity trumps consistency
4. Everything that can be clicked must be clearly recognizable as such
5. All unnecessary information should be removed from a page
6. Text should be formatted to support scanning, i.e.
   1. Plenty of headings should be used
   2. Headings should should use huge size differences and should be much closer to the section they introduce than to the section they follow.
   3. Long paragraphs ("wall of words") should be avoided
   4. Listings should be used wherever possible
   5. Key terms can be highlighted (sparingly)
7. Help Icons should be added to every input element
8. Examples should be preferred over theoretic explanations
9. The Homepage should answer the five W-questions
   1. What is this site?
   2. What can I do here?
   3. What do they have here?
   4. Why should I be here and not somewhere else?
   5. Where do I start?
10. The site should work on all common devices, i.e. Smartphones, Tablets and Monitors.

## Krug Quotes

Below you can find a selection of interesting statements from [Krug, 2014](References#krug-2014). Direct quotes are denoted by *italic text*.

1. *[...] as far as is humanly possible, when I look at a Web page it should be self-evident. Obvious. Self-explanatory. I should be able to "get it" - what it is and how to use it - without expending any effort thinking about it.*
2. Things to avoid are:
   1. *cute or clever names, marketing-induced names, company-specific names, and unfamiliar technical names.*
   2. *links and buttons that aren't obviously clickable*
3. *The fact that the people who built the site didn't care enough to make things obvious - and easy - can erode our confidence in the site and the organization behind it.*
4. *We don't read pages. We scan them.*
5. *We don't make optimal choices. We satisfice.* (I.e., *In reality, [...] we don't choose the best option - we choose the first reasonable option [...].)
6. *Faced with the fact that your users are whizzing by, there are some important things you can do to make sure they see and understand as much of what they need to know - and of what you want them to know - as possible:*
   1. *Take advantage of conventions*
      1. *Users expect the logo identifying the site to be in the top-left corner [...] and the primary navigation to be across the top or down the left side*.
      2. *Many elements have a standardized appearance, like the icon that tells you it's a link to a video, the search icon, and the social networking sharing options.*
   2. *Create effective visual hierarchies*
   3. *Break pages up into clearly defined areas*
   4. *Make it obvious what's clickable*
   5. *Eliminate distractions*
   6. *Format content to support scanning*
7. *Eye-tracking studies of Web page scanning suggest that users decide very quickly in their initial glances which parts of the page are likely to have useful information and then rarely look at the other parts - almost as though they weren't there. (Banner blindness - the ability of users to completely ignore areas they think will contain ads - is just the extreme case.)*
