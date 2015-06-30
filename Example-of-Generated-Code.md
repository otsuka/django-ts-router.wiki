#### URLconf

```py
# urls.py

from django.conf.urls import url

urlpatterns = [
    url(r'^$', views.index, name='index'),
    url(r'^(?P<question_id>[0-9]+)/$', views.detail, name='detail'),
    url(r'^articles/(?P<year>[0-9]{4})/$', views.year_archive, name='news-year-archive'),
    url(r'^articles/(?P<year>[0-9]{4})/(?P<month>[0-9]{2})/$', views.month_archive, name='news-month-archive')
]
```

#### Generated TypeScript code

```ts
module django.tsrouter {

    export var NEWS_YEAR_ARCHIVE:string = "news-year-archive";
    export var DETAIL:string = "detail";
    export var NEWS_MONTH_ARCHIVE:string = "news-month-archive";
    export var INDEX:string = "index";

    interface RoutePattern {
        pattern: string;
        arguments: string[];
    }

    var urlPatterns:{[name: string]: RoutePattern} = {
        "news-year-archive": {
            "pattern": "/articles/<year>/",
            "arguments": [
                "year"
            ]
        },
        "detail": {
            "pattern": "/<question_id>/",
            "arguments": [
                "question_id"
            ]
        },
        "news-month-archive": {
            "pattern": "/articles/<year>/<month>/",
            "arguments": [
                "year",
                "month"
            ]
        },
        "index": {
            "pattern": "/",
            "arguments": []
        }
    };

    export function reverse(name:string, args:{[arg: string]: string | number} = {}):string {
        var routePattern:RoutePattern = urlPatterns[name];
        var pattern:string = routePattern.pattern;
        var argumentNames:string[] = routePattern.arguments;

        if (argumentNames.length < 1) {
            return pattern;
        }

        argumentNames.forEach((definedArgName) => {
            var argVal:string | number;
            if (definedArgName in args) {
                argVal = args[definedArgName];
            } else {
                throw new Error('An argument "' + definedArgName + '" must be given.')
            }

            pattern = pattern.replace(new RegExp("<" + definedArgName + ">"), String(argVal));
        });

        return pattern
    }

    export function getNewsYearArchiveURL(year:string):string {
        var args:{[arg: string]: string} = {};
        args["year"] = year;
        return reverse(NEWS_YEAR_ARCHIVE, args);
    }

    export function getDetailURL(question_id:string):string {
        var args:{[arg: string]: string} = {};
        args["question_id"] = question_id;
        return reverse(DETAIL, args);
    }

    export function getNewsMonthArchiveURL(year:string, month:string):string {
        var args:{[arg: string]: string} = {};
        args["year"] = year;
        args["month"] = month;
        return reverse(NEWS_MONTH_ARCHIVE, args);
    }

    export function getIndexURL():string {
        var args:{[arg: string]: string} = {};
        return reverse(INDEX, args);
    }
}
```

#### Transpiled JavaScript code

```js
var django;
(function (django) {
    var tsrouter;
    (function (tsrouter) {
        tsrouter.NEWS_MONTH_ARCHIVE = "news-month-archive";
        tsrouter.DETAIL = "detail";
        tsrouter.INDEX = "index";
        tsrouter.NEWS_YEAR_ARCHIVE = "news-year-archive";
        var urlPatterns = {
            "news-month-archive": {
                "pattern": "/articles/<year>/<month>/",
                "arguments": [
                    "year",
                    "month"
                ]
            },
            "detail": {
                "pattern": "/<question_id>/",
                "arguments": [
                    "question_id"
                ]
            },
            "index": {
                "pattern": "/",
                "arguments": []
            },
            "news-year-archive": {
                "pattern": "/articles/<year>/",
                "arguments": [
                    "year"
                ]
            }
        };
        function reverse(name, args) {
            if (args === void 0) { args = {}; }
            var routePattern = urlPatterns[name];
            var pattern = routePattern.pattern;
            var argumentNames = routePattern.arguments;
            if (argumentNames.length < 1) {
                return pattern;
            }
            argumentNames.forEach(function (definedArgName) {
                var argVal;
                if (definedArgName in args) {
                    argVal = args[definedArgName];
                }
                else {
                    throw new Error('An argument "' + definedArgName + '" must be given.');
                }
                pattern = pattern.replace(new RegExp("<" + definedArgName + ">"), String(argVal));
            });
            return pattern;
        }
        tsrouter.reverse = reverse;
        function getNewsMonthArchiveURL(year, month) {
            var args = {};
            args["year"] = year;
            args["month"] = month;
            return reverse(tsrouter.NEWS_MONTH_ARCHIVE, args);
        }
        tsrouter.getNewsMonthArchiveURL = getNewsMonthArchiveURL;
        function getDetailURL(question_id) {
            var args = {};
            args["question_id"] = question_id;
            return reverse(tsrouter.DETAIL, args);
        }
        tsrouter.getDetailURL = getDetailURL;
        function getIndexURL() {
            var args = {};
            return reverse(tsrouter.INDEX, args);
        }
        tsrouter.getIndexURL = getIndexURL;
        function getNewsYearArchiveURL(year) {
            var args = {};
            args["year"] = year;
            return reverse(tsrouter.NEWS_YEAR_ARCHIVE, args);
        }
        tsrouter.getNewsYearArchiveURL = getNewsYearArchiveURL;
    })(tsrouter = django.tsrouter || (django.tsrouter = {}));
})(django || (django = {}));
```