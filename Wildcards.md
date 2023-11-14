# Wildcards

## Function Structure

Wildcard String: `"fn[fName]([args])*{-[code]-}"`

<pre>
fn <kbd>main<kbd>fName</kbd></kbd>(<kbd>command<kbd>args</kbd></kbd>) 
{-
    <kbd>echo hi<kbd>code</kbd></kbd>
-}
</pre>

## Initializer

Wildcard String: `"@init"`

<pre>
@init
// -> @echo off & setlocal enabledelayedexpansion

fn main(command) 
{-
    echo hi
-}
</pre>