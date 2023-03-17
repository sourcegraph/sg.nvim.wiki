# Convenient Tooling and Scripts

(add a heading and a description for each example script)

## Open sourcegraph in neovim from command line

```
# usage: sggh tjdevries/sam.py src/sam.py
# which replaces `nvim sg://github.com/tjdevries/sam.py/-/src/sam.py`

sggh () # sggh: Sourcegraph Github
{
  nvim "sg://github.com/${1}/-/${2}"
}
```

Source: https://github.com/sourcegraph/sg.nvim/issues/10#issue-1561410817