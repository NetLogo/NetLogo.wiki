breed [ nodes node]
breed [packets packet]
undirected-link-breed [blue-links blue-link]
nodes-own[ phermone-level moveTime source-dest congestion]
packets-own[path curr-host  destination-node curr-neighbours time-stamp]
globals[source destination destination-packet n ]
to setup
  reset-ticks
  clear-all
  setup-nodes
  update-network-graph

end

to setup-nodes
    set destination-packet 0
    reset-ticks
   set-default-shape nodes "circle"
  create-nodes num-of-nodes [
    setxy ((random 25) - 10) ((random 25) - 10)
    ;setxy random-xcor random-ycor
    set color black
    set size 2
    set source-dest false
    set phermone-level random 100 + 1
    set congestion (500 / phermone-level)
    ]
    set source one-of nodes
    set destination one-of nodes
    ask source[set color green set source-dest true setxy 14 13 set label "source"]
    ask destination [set color red set source-dest true setxy -7 -7 set label "destination"]

end

to update-network-graph

ask nodes[
 ask my-links[if(link-length > transmission-range)[die]]
 create-links-with other nodes in-radius transmission-range
 ask links with[link-length = 0][die]

]
end
to go

  tick-advance 1
  moveRandomWalk
  update-network-graph

 ;Clear  “arrived  at  destination”  packet  counter  //  this  is  not  a  global  variable  !!  It’s  a  local  one  at
 ;the  destination  node.
set destination-packet 0
generateAntForwardPacket
moveAntpacket
backwardAnt
evaporate
update-node-colors
end

to update-node-colors
     ask nodes with [source-dest = false] [
     let colorp ( phermone-level / 50)
     set color colorp
  ]
  end





to moveRandomWalk
   ask nodes[
   if-else(moveTime = 0)[
      rt random 360
      set moveTime random maxMoveTime

   ]
   [
     set moveTime moveTime - 1
     ]
   if((xcor >= max-pxcor) or (ycor >= max-pycor))[
   Set  heading heading + pi
   ]
   let speed (random maxSpeed)
   if (speed < minSpeed )[set speed minSpeed]
   repeat 3 [fd speed * 0.1]
   ]
 end

 to generateAntForwardPacket
   if (count packets < num-packets) [
     create-packets (num-packets - count packets) [
     set shape "bug"
     set color grey
     set size 1.3
     set xcor [xcor] of source
     set ycor [ycor] of source
     set curr-host source
     set destination-node destination
     set path (list curr-host)
     set time-stamp 0
   ]
     ]
 end

 to backwardAnt
 if (destination-packet > 0 )[
 create-packets destination-packet[
     set shape "bug"
     set color grey
     set size 1.3
     set xcor [xcor] of destination
     set ycor [ycor] of destination
     set curr-host destination
     set destination-node source
     set path (list curr-host)
     set time-stamp 0
 ]

 ]
end

  to moveAntpacket
 ask packets[

     ask curr-host [
     set n link-neighbors]

     set n n with [not member? self [path] of myself]

     if-else(any? n)
    [
     let curr-destination-node destination-node
     let next-selected-node curr-host
     let checkdestination false




     ask curr-host [if (link-neighbor? curr-destination-node)[set checkdestination true ]]
     if-else (checkdestination)
     ;checkfordestination
     [

     set xcor [xcor] of curr-destination-node
     set ycor [ycor] of curr-destination-node
     set color pink
     set destination-packet destination-packet + 1
     die

     ]
   ;notdestination
   [
     set next-selected-node choose-next-node curr-host n
   if(next-selected-node ="dead")[die]]

  if (next-selected-node != nobody) [
    set curr-host next-selected-node
    set xcor [xcor] of curr-host
    set ycor [ycor] of curr-host
    set path lput curr-host path
    increasePheromoneLevel curr-host
   ]
  set time-stamp time-stamp + 1
   ][
   die
   ]

 ]


end

to increasePheromoneLevel[curr-hostp]
  ask curr-hostp[ if (phermone-level < maxAllowedPhermoneLevel - reinforcementRate)
[
  set phermone-level phermone-level + reinforcementRate
]
  set congestion (500 / phermone-level)
  ]

end

to evaporate
let flag false
;ask nodes[if (phermone-level < 0) [set flag true]]

;if(flag != true)[
  ask nodes with [phermone-level > 0][set phermone-level phermone-level * ((100 - evaporation-rate) / 100)]
 ; ]

end


to-report choose-next-node [current-node remaining-nodes]
  let probabilities calculate-probabilities current-node remaining-nodes
  if(probabilities = "dead")[report "dead"]
  let rand-num random-float 1
  report last first filter [first ? >= rand-num] probabilities
end

to-report calculate-probabilities [current-node remaining-nodes]
  let transition-probabilities []
  let denominator 0
  ask remaining-nodes [

    ask current-node [
      let next-edge link-with myself

      let cost 0
      ask next-edge[set cost  link-length * 100]
      let transition-probability (ceiling (([phermone-level] of myself) ^ alpha) * ((1 / cost) ^ beta) * ([congestion] of myself) ^ congestion-factor )
      set transition-probabilities lput (list transition-probability myself) transition-probabilities
      set denominator (denominator + transition-probability)

    ]
  ]

  let probabilities []
  foreach transition-probabilities [
    let transition-probability first ?
    let destination-node-next last ?
    if(denominator = 0)[ report "dead"]
    set probabilities lput (list (transition-probability / denominator) destination-node-next) probabilities
  ]

  ;; Sort the probabilities
  set probabilities sort-by [first ?1 < first ?2] probabilities

  ;; Normalize the probabilities
  let normalized-probabilities []
  let total 0
  foreach probabilities [
    set total (total + first ?)
    set normalized-probabilities lput (list total last ?) normalized-probabilities
  ]

  report normalized-probabilities
end