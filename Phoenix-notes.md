# Notes about using/writing Phoenix

-----

# Ruby -> Elixir/Phoenix Rosetta

#### Define Function
- `def fn() end` -> `def fn() do end`

#### Define Module
- `module Module` -> `defmodule Module`

#### Include Module
- `include Module` -> `use Module, :module`

# Phoenix

## Pattern Matching

#### In Function Headers
- `def world(conn, %{"name" => name})`

## Config
- Live in `/config`
- `use Mix.Config`

## Plugs
- Implement interface which takes and returns Conn
- Can be Module or :atom

## Connection Pipeline

    connection
    |> endpoint     # Chosen by config. Eg Squad.Endpoint
    |> router       # Chosen by endpoint. Eg Squad.Router
    |> pipeline     # Chosen by router. Eg pipe_through :api
    |> controller   # Chosen by controller. Eg Squad.EventsController

#### Pipeline Example

    HTTP/1.1 POST /api/event; {JSON} # Some json api endpoint
    Squad.Endpoint # Receives connection as Con object
    *passes to*
    Squad.Router # Decide what to do with Conn
    *pipes through*
        :api # Pipeline that ensures json, etc
    *passes to*
    Squad.EventsController # Where event model will be created, stored
    *constructs response and returns Conn*




## Endpoints
- **Where "web server hands off connection to application code"**
- Chain of Plugs
    - e.g. `connection |> Plug.Static.call |> Plug.Session.call |> Hello.Router.call`
- Configured by `config.exs`
- Live in `/lib`
- Sets up application root, secret keys, pubsubs, etc

## Routers
- **Where decisions are made based on scope**
- Chosen by a Endpoint
- Routes connection through pipelines and into Controller **based on scope**

## Pipeline
- **Reusable chain of functions for Routers, etc**
- Used by Routers to run set of plugs **based on scope**
- `pipeline :name do ... end`

## Controllers
- Live in `/web`
- Named `Module.SomeController`

#### Directories
- `config` - config files
- `lib` - library files
- `web` - same as `lib`, but code autoreloads

#### Start Server
- `$ mix phoenix.server # Starts the server`

## Templates

#### Inject Elixir
- Inline example: `<%= String.capitalize @name %>`
