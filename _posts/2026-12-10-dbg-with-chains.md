---
title: dbg/1 adds a new reason to use with more often
ai_generated: true
---

![Banner]({{ '/assets/posts/2026-12-10-dbg-with-chains/banner.png' | relative_url }})

Wrap `dbg()` around a `with` chain and Elixir doesn't print just the result. It walks the chain and prints every clause beside its value, up to the clause that failed to match.

That behavior is the operational case for an argument Dave Thomas made in 2016. In [Over-using `with` in Elixir 1.2](https://pragdave.github.io/blog/2016/02/23/over-using-with-in-elixir-1-dot-2.html), he wrote that you rarely *need* `with`, "but you'd often benefit from using it." He was experimenting with putting every function-level local into a `with`, and found the discipline "drives me to create simpler, single-purpose functions." He called it "just unfounded opinion" and suggested trying it for a few weeks.

Dave's case was about code quality on its own terms. Elixir 1.18 adds a second reason. Since that release, almost nine years after Dave's post, `dbg/1` walks a `with` chain clause by clause. On 1.14 to 1.17 it prints only the result.

## Each `with` clause is its own debug label

Here's a transfer flow. One `=` for an idempotency key, then four `<-` steps that can fail:

```elixir
def transfer(from_id, to_id, amount) do
  with idempotency_key = build_key(from_id, to_id, amount),
       {:ok, source} <- get_account(from_id),
       {:ok, dest} <- get_account(to_id),
       :ok <- check_sufficient_funds(source, amount),
       {:ok, txn} <- execute_transfer(source, dest, amount, idempotency_key) do
    {:ok, txn}
  end
end
```

To see why this fails for a given input, pipe it into `dbg`:

```elixir
def transfer(from_id, to_id, amount) do
  with idempotency_key = build_key(from_id, to_id, amount),
       {:ok, source} <- get_account(from_id),
       {:ok, dest} <- get_account(to_id),
       :ok <- check_sufficient_funds(source, amount),
       {:ok, txn} <- execute_transfer(source, dest, amount, idempotency_key) do
    {:ok, txn}
  end
  |> dbg()
end
```

`dbg` walks the chain and prints each clause's call beside the value it produced:

```text
[lib/wealth/transfers.ex:12: Wealth.Transfers.transfer/3]
With clauses:
build_key(from_id, to_id, amount) #=> "txn:1:2:9999"
get_account(from_id) #=> {:ok, %{id: 1, balance: 5000}}
get_account(to_id) #=> {:ok, %{id: 2, balance: 0}}
check_sufficient_funds(source, amount) #=> {:error, :insufficient_funds}

With expression:
with idempotency_key = build_key(from_id, to_id, amount),
     {:ok, source} <- get_account(from_id),
     {:ok, dest} <- get_account(to_id),
     :ok <- check_sufficient_funds(source, amount),
     {:ok, txn} <- execute_transfer(source, dest, amount, idempotency_key) do
  {:ok, txn}
end #=> {:error, :insufficient_funds}
```

The `=` clause shows up in the walk too.

You don't sprinkle `IO.inspect/2` calls through the function or invent labels for them. The call expression in each clause is its own label. The chain `dbg` shows is the chain you wrote.

## The missing half of Dave's argument

Write the same transfer without `with` and each step that can fail needs its own `case`, nested inside the one before. Pipe that into the same `dbg()` call and it expands only the outer `case`: the first `get_account/1` call, then the whole nested block and its final result. To find which inner step failed you'd scatter inspect calls through the body, invent labels, then remember to take them out.

The structure that makes the code readable is the structure `dbg` understands.

`with` still has costs. A single `else` block can flatten different errors into one awkward match, and not every chain wants pattern-match semantics. What `dbg` changes is the cost-benefit on the cases where `with` is a judgment call.

If you take Dave's wider advice, Credo's [`Refactor.WithClauses`](https://credo.hexdocs.pm/Credo.Check.Refactor.WithClauses.html) check will fight you. It flags a `with` whose first or last clause is a plain `=` instead of `<-`, which is the pattern Dave used in his 2016 examples. It flags `transfer/3` above too, because of the `idempotency_key` clause.

Credo's reason is that setup belongs before the `with`, so the chain holds only the steps that can fail. Move `idempotency_key` out, though, and `dbg` no longer prints it beside its value. I'd disable the check and accept the cost: a reader tells setup from steps by `=` versus `<-`.

## Try this

Before 1.18, reaching for `with` was a question of style. Now it also decides whether `dbg` can show you which step failed.

Find a function with two or three nested `case`s on `{:ok, _}` results. Rewrite it as a `with`. Pipe the result into `dbg()` and run it against the input you want to trace. See whether the output tells you what you need without a single inspect call.

## Acknowledgment

I used AI assistance to draft and edit this post. The ideas are my own. The argument, the examples, and the recommendation came out of my own work, and I stand behind them. The tool helped me get them onto the page.
