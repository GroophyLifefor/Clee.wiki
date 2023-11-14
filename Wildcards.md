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

`Start position have to be 0.`

<pre>
<kbd><kbd>@init</kbd><kbd>[Line 0, Position 0]</kbd></kbd>
// \-> <kbd>@echo off & setlocal enabledelayedexpansion</kbd>

fn main() 
{-
    echo hi
-}
</pre>

## Debugger

Wildcard String: `";debugger"`

<pre>
@init

fn main() 
{-
    echo hi
    <kbd>;debugger</kbd>
-}
</pre>

## Return

Wildcard String: `"./return([args])"`

<pre>
@init

fn main() 
{-
    ; var = ./get()
    <kbd>echo %var%
 <kbd>\-> hello</kbd></kbd>
-}

fn get()
{-
    <kbd>./return(hello)</kbd>
-}
</pre>