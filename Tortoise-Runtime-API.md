This is where all the supported API calls and associated documentation will live.

# Form of API
It is currently under discussion the final form of this API.

## Wide API
## Deep API

# Current API

## AgentSet
    self: Any = EAS.self
    count(agents: ArrayJS[AgentWrapper]): Int = EAS.count(agents.toUnwrappedSeq)
    ask(agent: AgentWrapper, f: JSFunc): Unit = EAS.ask(Seq(agent.value), f.toThunk[Unit])
    ask(agents: ArrayJS[AgentWrapper], f: JSFunc): Unit = EAS.ask(agents.toUnwrappedSeq, f.toThunk[Unit])
    agentFilter(agents: ArrayJS[AgentWrapper], f: JSFunc): ArrayJS[AgentWrapper] = EAS.agentFilter(agents.toUnwrappedSeq, f.toBooleanThunk)
    die(): Unit = EAS.die()
    getTurtleVariable(varNum: Int): AnyJS = EAS.getTurtleVariable(varNum)
    getPatchVariable(varNum: Int): AnyJS = EAS.getPatchVariable(varNum)
    setTurtleVariable(varNum: Int, value: AnyJS): Unit = EAS.setTurtleVariable(varNum, value)
    setPatchVariable(varNum: Int, value: AnyJS): Unit = EAS.setPatchVariable(varNum, value)

## Prims
    fd(dist: Double): Unit = EPrims.fd(dist)
    bk(dist: Double): Unit = EPrims.bk(dist)
    right(angle: Int): Unit = EPrims.right(angle)
    left(angle: Int): Unit = EPrims.left(angle)
    setxy(x: Double, y: Double): Unit = EPrims.setxy(x, y)
    getNeighbors: ArrayJS[PatchWrapper] = EPrims.getNeighbors
    sprout(count: Int): Unit = EPrims.sprout(count)
    patch(x: Double, y: Double): PatchWrapper = EPrims.patch(x, y)
    randomxcor(): Double = EPrims.randomxcor()
    randomycor(): Double = EPrims.randomycor()

## Globals
    init(count: Int): Unit = EGlobals.init(count)
    getGlobal(varNum: Int): AnyJS = EGlobals.getGlobal(varNum)
    setGlobal(varNum: Int, value: AnyJS): Unit = EGlobals.setGlobal(varNum, value)

## Patch
    init(count: Int): Unit = EPatch.init(count)

## Turtle
    init(count: Int): Unit = ETurtle.init(count)

## World
    def generate(minX: Int, maxX: Int, minY: Int, maxY: Int): WorldWrapper = EWorld(minX, maxX, minY, maxY)

