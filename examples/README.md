## Examples

For more and up to date examples see [jQuery Terminal Examples](https://terminal.jcubic.pl/examples.php) on official website.

### Images in the terminal and in less

Load [less.js](../js/less.js) after jQuery Terminal. In terminal formatting,
`[[@;;;;URL]alt text]` displays an image. The same string works in `echo`
and in the pager. For this example, serve `diagram.png` next to the page
and add a `<div id="images"></div>` to the page.

```js
const diagram = '[[@;;;;diagram.png]Project dependency graph]';
$('#images').terminal({
    preview() {
        this.echo(diagram);
    },
    browse() {
        this.less(['Dependencies', diagram, 'End of diagram']);
    }
});
```

Run `preview` for inline output or `browse` to scroll through the image.
Press `q` to leave the pager. The pager draws the image on a canvas to
split it into rows, so images hosted on another origin need CORS support.

### Input and output redirects with pipe

Load [pipe.js](../js/pipe.js) after jQuery Terminal and add a
`<div id="pipes"></div>`. Each entry in `redirects` defines an operator
and a callback. Separate the operator from its arguments with spaces.

```js
const files = new Map();
$('#pipes').terminal($.terminal.pipe({
    say(word) {
        this.echo(word);
    },
    async copy() {
        this.echo(await this.read(''));
    },
    show(name) {
        this.echo(files.get(name));
    }
}, {
    redirects: [
        {
            name: '<<<',
            callback(word) {
                this.echo(word);
            }
        },
        {
            name: '>',
            output: true,
            async callback(name) {
                files.set(name, await this.read(''));
            }
        }
    ]
}));
```

* `say hello > greeting` saves the output in memory. Run `show greeting` to
  print `hello`. The callback decides where the text goes. Here, `Map.set`
  replaces a previous value under the same name.
* `say hello | copy <<< goodbye` prints `goodbye`. Input redirects run before
  the command. The first `echo` from an input redirect replaces pending pipe
  input. Further calls append lines. Setting `overwrite: false` in the pipe
  options currently does not disable this replacement.
* `copy <<< hello > greeting` combines both directions. A redirect with
  `output: true` runs after the command and reads what the command printed.
