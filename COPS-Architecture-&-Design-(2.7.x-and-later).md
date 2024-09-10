## Introduction

COPS has been around for ages, and it was developed before PHP architecture patterns and frameworks were in common use.

This can lead to some "strange" things in the way COPS is organized and how it handles web pages. For example, all the Pages below can be generated server-side by the HtmlRenderer or handled client-side with data from the JsonRenderer, and they both use a common set of Templates for most pages.

This Wiki page documents how COPS has been re-structured over the past few years and prepare for the future...

## Overall Architecture

The overall flow to handle a request and prepare a response now looks like this:

```mermaid
flowchart LR
  request((Request))
  endpoints[Endpoints]
  framework[Framework]
  handlers[Handlers]
  output[Output]
  response((Response))
  request --> endpoints --> framework --> handlers --> output --> response
  click framework "https://github.com/mikespub-org/seblucas-cops/tree/main/src"
  click handlers "https://github.com/mikespub-org/seblucas-cops/tree/main/src/Handlers"
  click output "https://github.com/mikespub-org/seblucas-cops/tree/main/src/Output"
```

The HTML/JSON and OPDS Output is still organized in Pages, each related to Calibre entities, and mapped to a common entry/link Model. These models are then enriched and rendered as needed for all HTML/JSON pages or OPDS feeds.

```mermaid
flowchart LR
  pages[Pages<br><br>page=...]
  calibre[Calibre<br>Entity<br>id=...]
  model[Model<br><br>entries & links]
  pages --> calibre --> model
  click pages "https://github.com/mikespub-org/seblucas-cops/tree/main/src/Pages"
  click calibre "https://github.com/mikespub-org/seblucas-cops/tree/main/src/Calibre"
  click model "https://github.com/mikespub-org/seblucas-cops/tree/main/src/Model"
```

## Framework & Input

The Framework was introduced in COPS 2.7.0 to move all custom code from the Endpoint scripts to dedicated Handlers.

Endpoint scripts now all share the same minimal code:
```php
use SebLucas\Cops\Framework;

require_once __DIR__ . '/config.php';

Framework::run('...');
```
and they are only differentiated by the `name` of the handler to be called. With COPS 3.x this code is replaced with a redirect to `index.php/name`

Within the Framework, the run() method is equally simple and basically covers the following steps:
1. get Request based on input
2. match Request to the right Handler based on name and Route
3. get Handler
4. let Handler handle the Request

In COPS 2.x both old-style URL parameters (getJSON.php?page=...&id=...) and new-style Route URLs (/authors/...) are supported by the Framework.

COPS 3.x will enable Route URLs by default. This gives us nicer-looking URLs, and it allows us to use a single front controller.

## Endpoints, Handlers & Output

Name | 2.x Endpoint | Handlers | Output | Pages
-----|--------------|----------|--------| -------
index | index.php | HtmlHandler | HtmlRenderer | yes
json | getJSON.php | JsonHandler | JsonRenderer | yes
feed | feed.php | FeedHandler | OpdsRenderer | yes
fetch | fetch.php | FetchHandler | FileRenderer | -
read | epubreader.php | ReadHandler | EPubReader | -
epubfs | epubfs.php | EpubFsHandler | = | -
zipfs | zipfs.php | ZipFsHandler | = | -
... | | | | 
restapi | restapi.php | RestApiHandler | RestApi | partial

All Handlers have a static `getRoutes()` method to define the Routes they support with the Framework.

Their `handle($request)` method will analyze the Request parameters and call the Output renderer to prepare the Response.

With Handlers using Pages, the current page is retrieved to be rendered further:
```php
$currentPage = PageId::getPage($page, $request);
```

## Routes, Pages & Calibre

Route | PAGE_ID | Page # | Pages | Calibre
------|---------|--------|-------|--------
/index | INDEX | index | PageIndex | *
/authors | ALL_AUTHORS | 1 | PageAllAuthors | BaseList[Author]
/authors/{id} | AUTHOR_DETAIL | 3 | PageAuthorDetail | Author
/books | ALL_BOOKS | 4 | PageAllBooks | BookList
/books/{id} | BOOK_DETAIL | 13 | PageBookDetail | Book
... | 

Routes for pages are defined in `PageHandler::getRoutes()` and used by both `HtmlHandler` and `JsonHandler`.
Other routes are defined in the corresponding handlers.

The PAGE_ID and page=... values are defined in `PageId`

## Entry & Link Model

TODO

## Templates

doT & Twig
