# King and queen versus king: how long can mate take?

English reading edition of the Chinese mathematical booklet. The section order, diagrams and links to the formal checks are retained. The prose is adapted for readability, not a line-by-line translation.

[Offline edition with the original Chinese booklet](https://github.com/felayerlatos/zerogate/releases/download/math-workbench-v1.1.0/MathWorkbench-Public.zip) · [Tagged Lean release](https://github.com/felayerlatos/kqk-a225551/releases/tag/v1.1.0)

## Contents

- [I. Problem and rules](#result)
- [II. White's upper bound](#plan)
- [III. Finite checks for White](#frame)
- [IV. Black's lower bound](#clock)
- [V. Finite checks for Black](#seed)
- [VI. Finding the proof in Lean](#cross)

<a id="result"></a>
## 01. How long can king and queen versus king take?

On an n × n board, White has king W and queen Q; Black has king B. White plays first and tries to force mate as quickly as possible. Black tries to delay it. Count only White's moves, including the mating move. The quantity a(n) is the worst of the shortest forced mates.

For every integer n ≥ 9, every legal start is winnable, and a(n) = F(n) = 2n − 3 − ⌊n/2⌋. Use zero-based coordinates and set s = ⌊n/2⌋. A position attaining the bound has W = (0,0), B = (s+1,s+1), and Q = (1,0) for 9 ≤ n ≤ 15 or Q = (0,2s−1) for n ≥ 16.

On a 75 × 75 board, one must show that White always has a way to mate within 110 moves, and that Black can hold the displayed start beyond 109. A single game lasting 110 moves proves neither statement. This is a reader's edition of a computer-assisted proof: it explains the reduction to finite checks and links to the Lean obligations. The diagrams are illustrations, not substitutes for the checks.

![Two 9 × 9 starts](figures/result.svg)

**Two 9 × 9 starts.** W, Q and B are the White king, White queen and Black king. With Q at (1,0) Black holds beyond move ten. Starting the queen on the red square (0,7) changes the shortest forced mate to ten.

**Verify:** [A225551](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/A225551.lean) · [NXCheck](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/NXCheck.lean) · [Theorem and axioms](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/reference/NXCheck.log) · [Alignment receipt](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/reference/StatementAudit.log)

<a id="rules"></a>
## 02. Turn “can force mate” into a recurrence

Distances are in the maximum norm, so a king moves a distance of one. A legal White-to-move start has three distinct squares on the board, nonadjacent kings, and Black not already in check. No fifty-move limit is imposed. The queen cannot slide through either king. Black may capture an unprotected queen. To test whether Black's destination is attacked, vacate Black's old square first.

Let Aₖ consist of legal starts White can win in at most k moves; A₀ is empty. For a legal White move to (U,P), let R contain all legal Black destinations and let J say that Black is in check. The move certifies membership in Aₖ₊₁ exactly when (J or R is nonempty) and for every V in R, V ≠ P and (U,P,V) belongs to Aₖ. An empty R is mate if J holds and stalemate otherwise.

The sets Aₖ increase. For a winnable start S, its shortest forced mate is the first k for which S belongs to Aₖ. A witness attaining the worst time makes the supremum a maximum.

![Mate and stalemate](figures/rules.svg)

**Mate and stalemate.** From the cropped corner, Q to A=(1,1) checkmates. Q to B′=(1,2) gives Black no move but does not give check.

**Verify:** [Original statement](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/OriginalSpec.lean) · [StatementAudit](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/StatementAudit.lean) · [HXWin](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/HXWin.lean) · [Alignment receipt](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/reference/StatementAudit.log)

<a id="small"></a>
## 03. The last 520 positions on the 9 × 9 board

For n from 9 through 17, construct Aₖ from the empty set. Evaluate the Black-to-move successor of a White move once, regardless of which predecessor led there. The existential White step and the universal Black step are then evaluated using the previous layer, never a partially updated layer.

The Lean representation packs coordinates in base n+1, leaving one unused digit per coordinate so shifts cannot wrap. Queen rays double their reach only after proving the jumped interval is clear. For each size the kernel checks that A_F covers all legal starts and the corner witness with Q = (1,0) is absent from A_(F−1). The 8 × 8 case is separate: it takes 10, not the 9 predicted by extending the formula.

On 9 × 9, without identifying board symmetries, the last two cumulative counts are 318,232 and 318,752. Moving the initial queen from (1,0) to (0,7) changes the witness from 11 to 10 White moves. These small-board counts illustrate the recurrence; they are not extrapolated.

**Verify:** [HXMask](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/HXMask.lean) · [HXBeam](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/HXBeam.lean) · [HXWin](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/HXWin.lean) · [HXFinite](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/HXFinite.lean)

<a id="square"></a>
## 04. Three useful facts from a 2 × 2 square

Put B = (0,0), with its three neighboring squares in the small square at (1,0), (0,1), (1,1). An external queen collinear with all three can only sit at (1,2) or (2,1). To see this, impose the four possible lines through (1,1), then intersect them with the lines through (1,0) and (0,1). Neither surviving queen square checks B.

Using adjacent copies of the square gives three constraints: an interior Black king has a legal move; at king distance at least three, no legal Black move implies corner stalemate; and at mate, the kings are exactly two apart. When one axis is separated by two at mate, Black must be at that edge and the queen differs from Black by at most one along that axis. These are geometric restrictions, not assumptions about optimal play.

![Intersect the lines through a, b and c](figures/square.svg)

**Intersect the lines through a, b and c.** If neither king covers these three squares, the two red queen squares are the only external points collinear with all three. Neither checks Black.

**Verify:** [KBase](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/KBase.lean) · [JXInside](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXInside.lean) · [JXLive](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXLive.lean)

<a id="plan"></a>
## 05. Go to the center before choosing an edge

For n ≥ 18 set E = n−1, L = ⌊E/2⌋ and ε = E−2L, so F = E+L−1. Let d be White's king distance to the central block [L,L+ε]². The stronger upper bound is E−1+d; since d ≤ L it implies F.

The plan uses three local estimates: at the wall with kings at distance at most three, eight moves suffice; at contact (king distance two) within four squares of any edge, fourteen suffice; at contact with White trailing by two toward a chosen edge at distance e, max(e+7,2e+4) suffices. The last estimate is directional. Do not force the edge choice before Black has shown where it will run.

**Verify:** [MXStart](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/MXStart.lean) · [MXUpper](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/MXUpper.lean) · [JXRail](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXRail.lean)

<a id="home"></a>
## 06. When the queen blocks the king's way inward

Reflect the axes so that the king is in the lower-left copy of the approach region. If the queen occupies the only square that decreases d, moving it costs one White move. The proof pays for that move by establishing the tighter continuation E−2+d, not by treating the queen move as free.

For a blocked diagonal, the useful queen destinations are (L+j,L+j), with j = ε or ε+2. The geometric cases pick a safe landing or a sideways entrance. Once the kings come within distance two, the corresponding contact lemma takes over. The diagram shows the two queen destinations on an 18 × 18 example.

![Two landing squares for the blocking queen](figures/home.svg)

**Two landing squares for the blocking queen.** On an 18 × 18 board the White king at (5,5) cannot step through its own queen at (6,6). The two candidate queen squares are (9,9) and (11,11). The crossed square (10,10) would already be in check.

**Verify:** [KXApproach](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/KXApproach.lean) · [KXSeat](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/KXSeat.lean) · [MXStart](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/MXStart.lean)

<a id="corner"></a>
## 07. Do not let a safe-looking move stalemate Black

A White king step can leave all the Black squares covered without giving check. The corner cases therefore have their own continuations. In the illustrated setup the queen leaves Black two squares to alternate between instead of sealing the last escape. Once the White king reaches its target, a single queen move mates at either Black square. The argument accounts for the queen move and avoids both stalemate and capture.

![Leave Black two squares](figures/corner.svg)

**Leave Black two squares.** Black can alternate between (0,0) and (0,1). Once White reaches (2,2), Q to (1,1) mates whichever seat Black occupies.

**Verify:** [JXCorner](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXCorner.lean) · [JXMarch](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXMarch.lean) · [JXLive](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXLive.lean) · [JXRail](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXRail.lean)

<a id="chase"></a>
## 08. At most one sideways loss during the chase

Track one coordinate of the White king relative to the chase origin. After h steps, its coordinate x lies in [−h,h]. If the Black coordinate y is at least x+2, x must have advanced to h, and if y ≤ x−2 it must have advanced to −h. The analogous statement applies to each axis.

If White's own queen blocks the diagonal, White can take a one-axis step. The queen's row then prevents Black crossing back after the White king clears it. The vertical axis retains the h-step guarantee; the horizontal axis can lag by one. The proof also records where the blocking queen was and which row has been crossed; those details are needed during short chases.

![One lost horizontal step](figures/chase.svg)

**One lost horizontal step.** Instead of stepping into its queen at (4,4), White steps to (3,4). Black is still above row four, which the queen can bar once the White king moves on.

**Verify:** [KXGreedy](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/KXGreedy.lean) · [KXTrack](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/KXTrack.lean) · [KXPursuit](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/KXPursuit.lean)

<a id="pay"></a>
## 09. Charge the chase and finish to the same clock

At contact, an axis that has continued at full speed supplies an edge bound. For the ordinary chase after h steps, a usable edge is at distance at most L+ε−h−1. Substituting the distance into the local budget max(e+7,2e+4) pays for the chase in the long cases. The proof also budgets the sideways loss and the earlier queen move.

Short chases provide less slack. Those entrances go into the bounded central lookahead below, and contacts reached early on the way to the center are handled separately. The proof takes the minimum over valid continuations, without assuming that all directions work.

**Verify:** [LXLanding](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/LXLanding.lean) · [LXCore](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/LXCore.lean) · [KXPursuit](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/KXPursuit.lean) · [MXUpper](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/MXUpper.lean)

<a id="frame"></a>
## 10. How to record a queen arbitrarily far away

Center coordinates at Black: w = W−B, q = Q−B. Retain the king coordinates in the local window, and clip each coordinate of the queen to [−6,6]. An endpoint ±6 means an entire tail, not a specific square. The abstraction only uses attacks known to be present: exact local rays and unobstructed rank or file attacks from distant queens. Uncertain distant diagonal attacks are not assumed.

Restrict White to moves guaranteed legal for the encoding. Include every real Black reply, plus uncertain replies and all possible encodings of their outcomes. A queen capture makes that White move fail. The predecessor operator Pre selects one permissible nonstalemating White move and demands that all its possible replies satisfy the continuation. This conservative direction is what makes an abstract win a real win.

**Verify:** [JXFrame](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXFrame.lean) · [JXGeo](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXGeo.lean) · [JXMask](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXMask.lean) · [JXLift](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXLift.lean) · [JXGame](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXGame.lean)

<a id="wall"></a>
## 11. Put the physical edges back into the local window

For a Black coordinate t, record z(t) = max(0,t+8−E) − max(0,8−t). There are 17 codes per axis, hence 289 edge codes. At code zero a step can leave that code unchanged because the true coordinate might have been more than eight squares from the wall.

A superset of Black replies cannot itself rule out stalemate. The local calculation certifies either true check or the existence of a true legal reply, using an exact local ray, a demonstrably safe square, or the geometry of a distant queen away from a corner. Starting at M₀(z) = ∅, build Mₜ₊₁ by Pre into all possible Mₜ(z′). Induction shows these layers are sufficient for mate. Layer 22 is enough for the uses in the proof, including edge contact and the eight- and fourteen-move cases.

**Verify:** [JXWall](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXWall.lean) · [JXBreath](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXBreath.lean) · [JXPortal](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXPortal.lean) · [JXPulse](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXPulse.lean) · [JXEdgeCert](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXEdgeCert.lean) · [JXRail](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXRail.lean)

<a id="drive"></a>
## 12. Eight budget offsets suffice in the interior

For a target direction f and edge distance e write the budget as 2e+c. After a Black step δ, e′ = e−f·δ and c′ = c−1+2f·δ. The total budget drops by exactly one even when Black moves away from the target.

For each direction, retain sets for c = −1,0,…,6, checking the edge handoff against the 22 layers and repeatedly removing entries that fail Pre. At the fixed point P₆ covers legal contact, and P₄ covers contact with White trailing by two in the target direction. The sets do not have to be largest. Induction on the total budget justifies the surviving entries.

**Verify:** [JXFlight](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXFlight.lean) · [JXDrive](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXDrive.lean) · [JXRail](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/JXRail.lean)

<a id="center"></a>
## 13. Let the next White turn choose the direction

With X = 2B−(E,E), the edge distance satisfies 2e_f = E−f·X. In budget E+c, union the directional sets P_(f,c+f·X). The bounded lookahead either uses this union immediately or chooses a single White move with all replies in H(X+2δ,c−1,r−1). The subsequent node may then choose a new direction. The current White move cannot depend on an unseen Black reply.

The recursion visits only ‖X‖ ≤ 19. If Black is within four squares of an edge there, E ≤ ‖X‖+8 ≤ 27. Therefore only boards 18 through 28 need the additional physical-wall filter, checked with M.

**Verify:** [LXHorizon](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/LXHorizon.lean) · [LXEntry](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/LXEntry.lean) · [LXTerminal](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/LXTerminal.lean)

<a id="cases"></a>
## 14. Reduce the short-chase entrances to finite ranges

Enumerate the two parities and the 16 king offsets of norm two. The ordinary approach, the approach after a queen move, the exact center, and the two short-chase cases retain separate budgets. The short ordinary chase uses h = 1,…,4; the adjusted one includes h = 0. The queen-obstruction case keeps the row crossing information as well as the shortened axis.

Convert these bounded entrances into X and query H at the budget and lookahead for each class. Special even-board entrances require either deeper lookahead or one of the two explicit distant-queen moves below. The listed Lean files supply the finite entrance checks and the handoff.

**Verify:** [LXApproachData](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/LXApproachData.lean) · [LXLandData](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/LXLandData.lean) · [LXPauseData](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/LXPauseData.lean) · [LXDeep](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/LXDeep.lean) · [LXLanding](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/LXLanding.lean)

<a id="skew"></a>
## 15. Two genuine long diagonals that clipping cannot see

For one straight-line exception, the exact relative queen at (−2,−t), t ≥ 6, can slide to (t−1,1). The board and blocker constraints certify this real move. For the other exception, White first puts the queen on the offset line x−y = 1 relative to the current Black king, by an unobstructed rank or file move.

The diagram shows the latter maneuver and its five Black replies. Some allow a queen slide immediately; the others first require a king move. The remaining branches have explicit queen slides or a direct handoff to H. These exceptional moves finish the coverage of the short entrances. Combining the two budget inductions yields E−1+d for all n ≥ 18.

![A distant diagonal matters](figures/skew.svg)

**A distant diagonal matters.** The queen moves from (17,4) to (17,16), setting up x−y=1. The green dots are the five legal Black replies; White need not choose the same edge afterwards.

**Verify:** [KXLong](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/KXLong.lean) · [KXSlant](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/KXSlant.lean) · [LXSkewData](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/LXSkewData.lean) · [LXSkew](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/LXSkew.lean) · [LXCore](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/LXCore.lean) · [MXUpper](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/MXUpper.lean)

<a id="clock"></a>
## 16. Why Black waits near the center

Use n ≥ 16 and the witness in the opening diagram. Suppose White can force mate in F−1 moves. After m king moves and z queen moves, k remain. Put C = (s,s), U = W−C, V = B−C and R = Q−C. Each U coordinate is at most m−s. The clock h = m+z−s+2 increases by one every turn and satisfies h+k = 2E−2s, so h and k have the same parity.

While Uₓ+Uᵧ ≤ −3, Black can stay clear by alternating between neighboring central seats whose coordinate sums are nonnegative. A queen move may require a new pair. When White first crosses this threshold, the king's sum is −2 or −1, and h ≥ z+1. Black must then enter a region that keeps the alleged White win impossible all the way down to the last move.

**Verify:** [GXRun](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/GXRun.lean) · [FXCold](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXCold.lean) · [GXHold](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/GXHold.lean) · [FXHot](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXHot.lean)

<a id="twochairs"></a>
## 17. Find two safe seats in a two-column window

Move the origin to Black. Unless the queen can be captured, find neighboring squares a,b off the queen's rank, file and diagonals. The first seat must be one step from the origin; the second may be the origin itself. When the distant White king cannot interfere, the two-column window x = −1,0 and y = −1,…,2 suffices.

At a bottom edge only y = 0,1,2 remain. The narrow window has three exceptions, shown in red. They come from the 2 × 2 square geometry or the queen on (0,2). The wider window supplies a pair in each case. The distance argument handles the physical edge exceptions rather than assuming this extra row always exists.

![The two-column window](figures/twochairs.svg)

**The two-column window.** Green shows the four-row window. At a bottom wall the red window retains three rows. The labels a, b and c mark the three queen positions that need separate treatment.

**Verify:** [KWindows](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/KWindows.lean) · [MWLip](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/MWLip.lean) · [MWEscape](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/MWEscape.lean)

<a id="distance"></a>
## 18. A king too far away cannot be rescued by fast queen moves

If White can force mate in k moves on n ≥ 4, the kings must be within k+1. The final move must be a queen move: a discovered check by the king would require that king to leave the blocking square and establish a two-square gap along a mating axis in one step, contrary to the local mate geometry.

To prove the distance bound, suppose Bₓ ≥ Wₓ+k+2 and let r = Wₓ+k+1. Black stays beyond r or on a pair of safe adjacent squares at x ≥ r. As the remaining budget decreases, r never increases. The two-column window supplies defensive seats, with extra checks at horizontal edges and corners. In the one-move base case, mate would require r to be the physical edge despite the maintained spare column.

**Verify:** [MWDistance](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/MWDistance.lean) · [MWEscape](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/MWEscape.lean) · [EXWallOne](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/EXWallOne.lean)

<a id="guard"></a>
## 19. Use the sum of the king coordinates to control the walls

Keep X = U+V, w = U−V and q = Q−B together. At the east edge the horizontal separation g = −wₓ equals k+h−Xₓ. Thus Xₓ+t ≤ h implies g ≥ k+t; reflect this argument for the other edges. Retaining the separation and queen information in the row makes it possible to choose t depending on the parity of k and the local geometry.

The resulting guard says: in a position satisfying all four wall constraints, if k ≥ 2 and White really could mate within k, Black would have to be interior. If k = 1, no mate is possible. This is why subsequent defensive replies in the local window are legal on the actual board.

**Verify:** [FXSpec](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXSpec.lean) · [FXRoom](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXRoom.lean) · [MWDistance](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/MWDistance.lean)

<a id="guardlast"></a>
## 20. Three apparent last-move exceptions

The guard leaves one case at k=1 and two at k=2. At the east edge use Black as the origin and reflect vertically if necessary. For k=1, with w=(−2,y), y<0 and q=(−3,1), the candidate mating queen destinations forced by the neighboring squares are (0,2) and (−1,0). Neither is reachable.

At k=2 and horizontal gap three, White must first reduce that gap to two. For q=(−2,1), the remaining Black escape or stalemate excludes a one-move finish. For q=(−3,2) with |wᵧ|≤1, Black either reaches the earlier one-move case or leaves only a supposed queen slide that runs through the White king. These checks discharge the guard's physical-wall exceptions.

**Verify:** [EXWallOne](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/EXWallOne.lean) · [EXWall](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/EXWall.lean) · [FXTwo](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXTwo.lean) · [FXRoom](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXRoom.lean)

<a id="seed"></a>
## 21. A 9 × 9 seed represents a growing region

Let Dᵣ = {v ∈ ℤ² : ‖v‖ ≤ r}. Each row stores a seed S inside D₄. For h ≥ 4, its meaning is X ∈ S+D_(h−4). For ordinary play use separate even and odd tables, and separate tables for two and one moves remaining. A row keeps each coordinate of w clipped at four, and the queen exactly inside D₃ or in one distant class. Black ensures that q is not collinear with its king. There are 1,776 rows.

The picture is not a chessboard: it shows 66 possible values of the coordinate sum for one even-table row. At h = 6, the seed point (0,3) also covers X = (2,5), since the allowed translation is (2,2).

![A seed of 66 coordinate sums](figures/seed.svg)

**A seed of 66 coordinate sums.** For w=(−2,−1) and q=(−3,−1), the red point (0,3) also covers X=(2,5) when h=6, by translating by (2,2).

**Verify:** [FXSpec](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXSpec.lean) · [FXMask](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXMask.lean) · [FXRoom](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXRoom.lean)

<a id="closure"></a>
## 22. One actual Black reply must protect both axes

After White moves, relative to the old Black square write u,p for White's pieces and a = u−w. For an allowed Black step δ, the receiving row has relative coordinates (u−δ,p−δ), and X becomes X+a+δ. Exclude adjacency to the White king and collinearity with the queen; queen capture is a success on its own.

For each permitted White move the checker needs a single δ taking a seed point T to T′ plus an error b of norm at most one. If X = T+e with ‖e‖ ≤ h−4, the new sum is T′+(e+b), with norm of the error at most (h+1)−4. Picking separate replies for the two coordinates would not prove this. The first entry at h=3 uses its own table with no extra translation.

**Verify:** [FXMask](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXMask.lean) · [FXAdvance](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXAdvance.lean) · [FXHot](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXHot.lean) · [GXHold](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/GXHold.lean)

<a id="black-rows"></a>
## 23. Cover every White move with finitely many classes

Group positions after a White move. Clip the king coordinates at five before subtracting a Black step; clipping at four afterwards preserves the needed information. This gives 112 king cases. For the queen there are 80 nonzero positions within D₄; outside it, at most one line through a neighboring square matters. There are 17 distant signatures: six rank or file, ten diagonal, and none. Together there are 97 queen classes.

After excluding overlaps and separating direct captures, the calculation handles 9,928 pairs. Working backwards finds every possible source row and White king displacement. Including additional hypothetical White moves, such as a slide whose blocker is not tracked, only adds obligations for the defensive certificate. It must not omit a genuinely legal White move.

**Verify:** [FXAdvance](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXAdvance.lean) · [FXGrid](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXGrid.lean)

<a id="black-build"></a>
## 24. Why the deletion procedure proves something

Start from the sets satisfying the four wall guards. Filter the two-move table against the one-move table, and require the odd table also to hand off from three moves to two. Alternately applicable ordinary tables are updated synchronously, removing points for which a White move has no suitable Black answer. The sets are finite, so deletion stops. The even and odd tables finish with 113,448 and 112,344 points respectively; equality is checked point by point, not inferred from a progress report.

The game proof itself is induction on remaining White moves. At one move the guard rules out mate. Otherwise the guard ensures Black is interior; an available reply captures the queen or lands in the appropriate next table. That contradicts the supposed win with one fewer move. The construction need not find a largest table, and the induction does not assume a cycle on the real board.

**Verify:** [FXGrid](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXGrid.lean) · [FXHot](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXHot.lean)

<a id="cross"></a>
## 25. From the two central seats into the protected region

The difficult remaining step is getting into the table. Before White crosses the threshold, the first two queen moves are handled by an explicit pair of seats and verified replacements. A first queen move near the center lies on its original anti-diagonal. After three or more queen moves the maintained seat invariant gives 0 ≤ Vₓ+Vᵧ ≤ z+1 and 2−z ≤ Vᵢ ≤ z, with endpoint exclusions.

Combining the seat bounds with Uₓ+Uᵧ ∈ {−2,−1} at the crossing yields ‖U+V‖ ≤ h−2. After subtracting the permitted translation, the seed cases are contained in a 5 × 5 window. Early crossings require separate branches. Follow the named entry lemmas to see how each real White move receives an actual legal Black response.

**Verify:** [GXRun](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/GXRun.lean) · [GXCamp](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/GXCamp.lean) · [GXRoutes](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/GXRoutes.lean) · [FXCold](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXCold.lean) · [FXSqueeze](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXSqueeze.lean) · [FXJoin](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/FXJoin.lean) · [GXCross](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/GXCross.lean)

<a id="detour"></a>
## 26. A real detour and one impossible queen slide

On n=16 with C=(8,8), subtract C from the coordinates. After six diagonal king steps, U=(−2,−2) and Black is at (0,1). White's queen goes from (−8,7) to (−2,1), and Black replies (1,2). The next White moves and Black destinations are: king (−1,−1) / (0,2); king (−1,0) / (1,2); king (−1,1) / (1,3); queen (−1,2) / (2,4); king (0,2) / (2,3).

At the end, w=(−2,−1), q=(−3,−1), X=(2,5), h=6 and eight White moves remain. The seed (0,3) covers this X and rules out mate within those eight moves. In the pictured branch, sliding from (−2,1) to (2,1) would pass through the White king at (−1,1). Ignoring that blocker invents a false counterexample. The diagram illustrates one branch; the Lean proof handles every legal White choice.

![A blocked slide is not a White move](figures/detour.svg)

**A blocked slide is not a White move.** The dashed red slide crosses the White king. The green move and reply are legal: Q to (−1,2), then Black to (2,4).

**Verify:** [GXHooks](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/GXHooks.lean) · [GXRise](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/GXRise.lean) · [GXEnd](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/GXEnd.lean) · [GXPay](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/GXPay.lean) · [GXHold](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/GXHold.lean) · [GXFlow](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/GXFlow.lean) · [GXSummit](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/GXSummit.lean)

<a id="spine"></a>
## 27. Five names connect the local arguments to the theorem

In the main source, allStarts says every legal start belongs to A_F. The theorem sharp says the explicit legal start attains F. The theorem greatest gives a maximum for the set of shortest forced mates; diameter identifies it with the original supremum; main states the equality in the requested integer form for natural n>8.

The finite proof handles both bounds for 9–15. For 16–17 use the finite upper bound and the general lower bound. For n ≥ 18 use the general upper and lower bounds. Since the witness is winnable in F but not in F−1, monotonicity excludes every shorter budget. For 75, on75 identifies the witness W=(0,0), Q=(0,73), B=(38,38) and its exact value of 110 White moves.

**Verify:** [A225551](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/A225551.lean) · [HXFinite](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/HXFinite.lean) · [MXUpper](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/MXUpper.lean) · [GXSummit](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/GXSummit.lean) · [NXCheck](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/NXCheck.lean)

<a id="receipt"></a>
## 28. Check that this is the original question

StatementAudit uses independently namespaced original definitions. It compares the rules, proves equality of the recursive Win predicates by induction on the number of White moves, identifies the two value functions, and transfers the result to the exact target type. Checkmate, stalemate, queen capture and the counting unit are all part of the comparison.

The linked proof receipts list propext, Classical.choice and Quot.sound. The finite certificates are data subjected to Lean checks, not externally asserted conclusions. The accompanying small calculators illustrate and independently reconstruct finite computations; they are not inputs trusted by the theorem. To rebuild the formal proof, follow the README in the tagged Lean release. The mathematical booklet and the reviewed formal result serve different reading needs.

**Verify:** [Original statement](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/OriginalSpec.lean) · [StatementAudit](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/StatementAudit.lean) · [NXCheck](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/src/NXCheck.lean) · [Theorem and axioms](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/reference/NXCheck.log) · [Alignment receipt](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/reference/StatementAudit.log) · [Proof guide](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/Guide.md)

The [offline edition](https://github.com/felayerlatos/zerogate/releases/download/math-workbench-v1.1.0/MathWorkbench-Public.zip) also contains the optional companion scripts and their recorded outputs.
