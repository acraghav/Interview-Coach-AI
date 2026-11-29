# Coding Question Bank

Contains the eighteen C1-C18 questions from the prep document and our three easy
warm-ups. All statements are paraphrased. IDs are stable; choose teaching order
from the skill, not from the numbering. No network access is required.

Only **Prompt**, **Example**, and **Contract** belong in the initial exercise.
Everything marked **Coach only** is for evaluating attempts and escalating hints.
Do not expose it before the learner tries. Complexity bounds assume ordinary
fixed-width arithmetic and expected constant-time hash operations where stated.

## W1. Two Sum

**Level:** Easy.
**Prompt:** Return the original indices of two different elements adding to a target.
**Example:** `[11,2,15,7]`, target `9` -> `[1,3]`.
**Contract:** Exactly one valid pair; duplicates and negative numbers are allowed. Do not reuse an index. Either index order is acceptable.
**Coach only - first hint:** What other value do you need after selecting one value?
**Coach only - reference:** Pair enumeration is O(N^2). Sorting `(value, originalIndex)` pairs plus two pointers is O(N log N) time and O(N) auxiliary space. A map of previously seen values to indices gives expected O(N) time and O(N) space; check before inserting the current value.
**Coach only - checks:** `[3,3]`, target `6` -> `[0,1]`; sorting must not replace original indices. Ask why each pointer move is safe on sorted values. Later follow-up: return all pairs.

## W2. Best Time to Buy and Sell Stock

**Level:** Easy.
**Prompt:** From daily prices, return the largest profit from at most one buy followed by one sale on a later day.
**Example:** `[7,1,5,3,6,4]` -> `5`.
**Contract:** Choosing no trade is allowed and returns `0`; empty or single-day input also returns `0`. Prices are nonnegative.
**Coach only - first hint:** For a given selling day, which earlier buying price is best?
**Coach only - reference:** Track the minimum earlier price and a global best profit. Sale minus purchase, not the reverse. A new minimum does not erase an earlier best. O(N) time, O(1) auxiliary space.
**Coach only - checks:** `[2,8,1,4]` -> `6`; `[7,5,3,1]` -> `0`; `[1]` -> `0`. Never sell before buying. Two same-index candidates have zero profit, not a valid profitable trade.

## W3. Valid Parentheses

**Level:** Easy.
**Prompt:** Decide whether a string of `()[]{}` has correctly matched and nested brackets.
**Example:** `"([])"` -> `true`; `"([)]"` -> `false`.
**Contract:** Every closer matches the most recent unmatched opener of the same type. Empty input is valid; unmatched brackets are invalid.
**Coach only - first hint:** Which unmatched opener must the next closer match?
**Coach only - reference:** A stack stores unmatched openers. Reject an empty stack or wrong top before popping; require an empty stack at the end. O(N) time, O(N) worst-case auxiliary space.
**Coach only - checks:** `"()]"` -> `false`; `"((("` -> `false`. Single-type follow-up: counter with early rejection on a closer at zero and a final zero check; `")("` disproves a final-count-only test. That variant uses O(1) space.

## C1. Add Two Numbers

**Level:** Medium.
**Prompt:** Add two numbers represented by linked lists whose digits run from ones place upward. Return a new linked list in the same digit order.
**Example:** `[2,4,3] + [5,6,4]` -> `[7,0,8]`, representing `342 + 465 = 807`.
**Contract:** Nonempty lists; digits `0..9`; unequal lengths allowed; no leading zeros except the number zero. Numbers may exceed built-in integer ranges, so do not convert the lists to integers.
**Coach only - first hint:** How does paper addition handle a column whose total exceeds nine?
**Coach only - reference:** Walk both lists with a carry; missing digits count as zero. Append `sum % 10`, carry `sum / 10` with integer division. Continue while either list or carry remains. A dummy head simplifies appending. O(max(M,N)) time, O(1) auxiliary space, O(max(M,N)) output storage.
**Coach only - checks:** `[9,9] + [1]` -> `[0,0,1]`; `[0] + [0]` -> `[0]`. Follow-up: digits in forward order, using stacks or permitted reversal.

## C2. Median of Two Sorted Arrays

**Level:** Hard.
**Prompt:** Return the median of two sorted arrays as if their values were merged. Aim for logarithmic rather than linear time.
**Example:** `[1,3]` and `[2]` -> `2.0`; `[1,2]` and `[3,4]` -> `2.5`.
**Contract:** Either array can be empty, but the combined input is nonempty. Duplicates and negative numbers are allowed. Even totals require the average of the two middle values.
**Coach only - first hint:** Can two partitions hold half the combined values without actually merging?
**Coach only - reference:** Baseline: merge or scan to the median in O(M+N). Binary-search a partition of the shorter array, choosing the other partition to keep the left half size `(M+N+1)/2`. Check both cross-boundary inequalities; use conceptual infinities at empty sides. Odd answer is the largest left value; even answer averages largest left and smallest right. O(log(min(M,N)+1)) time, O(1) auxiliary space.
**Coach only - checks:** `[]` and `[2]` -> `2.0`; `[1,1]` and `[1,1]` -> `1.0`. Avoid overflow when averaging integers; explain why the shorter array keeps the other partition in bounds.

## C3. Longest Substring Without Repeating Characters

**Level:** Medium.
**Prompt:** Return the length of the longest contiguous substring containing no repeated characters.
**Example:** `"pwwkew"` -> `3`, from `"wke"` or `"kew"`; `"pwke"` is not contiguous.
**Contract:** Empty input returns `0`. Agree on the character model; use ASCII for the initial fixed-array exercise, not an unstated assumption about all Unicode.
**Coach only - first hint:** When a duplicate arrives, how little of the current window must be removed?
**Coach only - reference:** A last-seen map moves `start` to `max(start, previousIndex+1)`, then records the new index. Track `best = max(best, right-start+1)`. A set with incremental removal is also correct. Expected O(N) time; O(min(N,A)) auxiliary space for alphabet size A, or O(A) for an allocated fixed table.
**Coach only - checks:** `"dvdf"` -> `3`; `"abba"` -> `2`; `"aa"` -> `1`; `""` -> `0`. A previous occurrence outside the window must not move start backward. Last-seen entries need a missing sentinel; Java arrays do not default to -1.

## C4. 3Sum

**Level:** Medium.
**Prompt:** Return every unique triplet of values whose sum is zero.
**Example:** `[-1,0,1,2,-1,-4]` -> `[[-1,-1,2],[-1,0,1]]`.
**Contract:** Use three different indices; values may repeat. Triplets are unique by values regardless of ordering. Output order is arbitrary; fewer than three values or no match gives an empty list.
**Coach only - first hint:** If one value is fixed, which earlier problem remains for the other two?
**Coach only - reference:** Sort, fix index i, then search the suffix with left/right pointers. Total below zero moves left rightward; above zero moves right leftward. On a match, record and advance past duplicate values; also skip repeated fixed values. O(N^2) time; constant search state plus the chosen sort's workspace, excluding output. Hash-based expected O(N^2) alternatives are valid if they enforce index availability and canonicalize triplets.
**Coach only - checks:** `[-2,1,3]` -> `[]` exposes reusing the only `1`; `[-2,1,1]` -> `[[-2,1,1]]` exposes losing duplicates in a global set; `[0,0,0,0]` -> `[[0,0,0]]`. Sort each three-value list before set insertion and never mutate a hashed list. Guard arithmetic overflow as needed.

## C5. Reverse Integer

**Level:** Medium.
**Prompt:** Reverse a signed 32-bit integer's decimal digits. Return zero if the reversed value falls outside the signed 32-bit range.
**Example:** `123` -> `321`; `-123` -> `-321`; `120` -> `21`; `1534236469` -> `0`.
**Contract:** Do not use 64-bit integers for the computation. Negative signs remain signs; trailing zeros disappear.
**Coach only - first hint:** Can you prove the next multiply-and-add is safe before performing it?
**Coach only - reference:** Repeatedly extract `digit = x % 10` and divide toward zero. Before `reversed*10+digit`, compare reversed with MAX/10 and MIN/10 and check the final boundary digits (7 and -8 in Java). O(D) time for D digits, O(1) auxiliary space.
**Coach only - checks:** Zero, Integer.MIN_VALUE, and near-overflow endings. Taking abs of MIN_VALUE can overflow. Python needs explicit 32-bit bounds and careful truncation behavior rather than Java's division assumptions.

## C6. Longest Consecutive Sequence

**Level:** Medium.
**Prompt:** Return the length of the longest run of consecutive integer values in an unsorted array.
**Example:** `[100,4,200,1,3,2]` -> `4`, from values `1,2,3,4`.
**Contract:** Values need not be adjacent in the input. Duplicates do not add length. Empty input returns zero. Aim for expected O(N) time.
**Coach only - first hint:** Which membership test identifies the beginning of a sequence?
**Coach only - reference:** Sorting and skipping duplicates is a valid O(N log N) baseline. For expected O(N), build a set, iterate its unique values, and expand from x only when x-1 is absent. Keep a local run count and a global best. O(N) auxiliary space. Explain the total visits across all walks, not just lookup cost.
**Coach only - checks:** `[1,2,2,3,7,8,9,10]` -> `4`; `[1,2,3,...,N]` becomes quadratic if expanded from every value. Do not iterate duplicate starts in the input. Prevent predecessor/successor arithmetic from wrapping at integer limits.

## C7. Group Anagrams

**Level:** Medium.
**Prompt:** Group words containing exactly the same letters with the same frequencies.
**Example:** `["eat","tea","tan","ate","nat","bat"]` -> `[["eat","tea","ate"],["tan","nat"],["bat"]]`.
**Contract:** Lowercase English letters for the initial exercise. Empty words are valid. Group and word ordering is arbitrary. Return groups of original words, not sorted key strings.
**Coach only - first hint:** What representation is identical for all permutations of the same letters?
**Coach only - reference:** For N words of maximum length K, sorted-letter keys cost O(N + total characters * log(K+1)) time, including processing empty words. Count-based keys cost O(total characters + 26*N). Fixed-order labeled counts such as `a1e1t1` are unambiguous; rebuilding sorted letters from counts is also valid. Store original-word references. Sorted keys and group references use O(N + total characters) worst-case space; count-key storage depends on the count representation, plus O(N) references.
**Coach only - checks:** `["aab","abb",""]` has three groups. A plain set of letters loses multiplicity. Java raw arrays lack content-based equality; use an immutable string or an appropriate immutable value key. Concatenating unlabeled counts without separators can collide.

## C8. Container With Most Water

**Level:** Medium.
**Prompt:** Choose two vertical walls from an array of nonnegative heights to maximize the container's capacity.
**Example:** `[1,8,6,2,5,4,8,3,7]` -> `49`, from indices 1 and 8.
**Contract:** At least two heights. Capacity is `min(height[left],height[right]) * (right-left)`. Return capacity, not indices. Interior walls do not change this two-wall container's capacity.
**Coach only - first hint:** What limits capacity if you retain the shorter wall while narrowing the width?
**Coach only - reference:** Begin at the two ends, record capacity, then discard the shorter wall by moving its pointer inward. Equal heights allow either pointer to move. Retaining the shorter wall cannot yield a better narrower pair, so discarding it is safe. O(N) time, O(1) auxiliary space. Brute-force all pairs is O(N^2).
**Coach only - checks:** `[1,1]` -> `1`; `[0,0]` -> `0`; `[5,5,5]` -> `10`. The tallest two walls alone need not be optimal. Require `left < right`, preserve best capacity, and do not confuse index movement with height comparison.

## C9. Trapping Rain Water

**Level:** Hard.
**Prompt:** Unit-width bars have nonnegative heights. Return the total water retained above them after rain.
**Example:** `[0,1,0,2,1,0,1,3,2,1,2,1]` -> `6`.
**Contract:** Water is accumulated across positions, not the capacity of one chosen wall pair. Fewer than three bars trap no water.
**Coach only - first hint:** What boundaries constrain the water directly above one position?
**Coach only - reference:** Prefix and suffix maxima give water `min(leftMax,rightMax)-height` at each index, O(N) time and O(N) space. Two pointers with maintained boundary maxima reduce auxiliary space to O(1); explain why the side with the lower known boundary can be finalized. A monotonic stack is another valid O(N) approach.
**Coach only - checks:** `[2,0,2]` -> `2`; `[3,2,1]` -> `0`; `[4,2,0,3,2,5]` -> `9`. Never add negative water. Follow-up: two-dimensional bars require a different boundary exploration, commonly a min-heap.

## C10. Longest Palindromic Substring

**Level:** Medium.
**Prompt:** Return a longest contiguous substring that reads identically forward and backward.
**Example:** `"babad"` -> `"bab"` or `"aba"`; `"cbbd"` -> `"bb"`.
**Contract:** Return the substring, not only its length. Any longest tie is accepted. Empty input returns an empty string. Use an agreed character model.
**Coach only - first hint:** Where can the center of an odd-length versus an even-length palindrome lie?
**Coach only - reference:** Expand around every character and every gap, keeping the best start and length. O(N^2) time, O(1) auxiliary space excluding the returned string. Dynamic programming is valid with O(N^2) space. Do not require Manacher's algorithm unless the learner requests the linear-time variant.
**Coach only - checks:** `"bb"` -> `"bb"`; `"a"` -> `"a"`; `""` -> `""`. Check boundaries before character access and avoid including the first mismatched pair in the result.

## C11. Maximum Coins From K Consecutive Bags

**Level:** Medium.
**Prompt:** Bags occupy every integer position. Each nonoverlapping segment `[left,right,coins]` assigns the same coin count to every bag in its inclusive range. Choose exactly K consecutive positions to maximize total coins.
**Example:** `[[8,10,1],[1,3,2],[5,6,4]]`, K `4` -> `10`, from positions `3..6`.
**Contract:** Gaps contain zero coins. Up to 100000 segments; positions and K up to 10^9, positive K and positive segment counts up to 1000. Do not allocate an array covering the number line. Use 64-bit totals.
**Coach only - first hint:** Where can the slope of a moving window's total change?
**Coach only - reference:** Sort segments and build totals/prefix sums. A binary-search prefix function F(x) counts coins through x including a partial segment. A window sums to F(end)-F(start-1). Test windows starting at each segment's left edge and ending at each right edge. O(N log N) time, O(N) auxiliary space. A two-sided sweep is also valid.
**Coach only - checks:** `[[1,10,3]]`, K `2` -> `6`; large gaps; a window clipping both ends. Explain why endpoint candidates cover an optimum; inclusive length is right-left+1. Do not confuse count of segments with count of bags.

## C12. Merge Intervals

**Level:** Medium.
**Prompt:** Merge all overlapping intervals in an unsorted list into nonoverlapping intervals covering the same positions.
**Example:** `[[8,10],[1,3],[15,18],[2,6]]` -> `[[1,6],[8,10],[15,18]]`.
**Contract:** Each start is at most its end. Touching endpoints overlap; nested intervals are allowed; empty input returns an empty list.
**Coach only - first hint:** After sorting starts, which already-merged interval can the next interval overlap?
**Coach only - reference:** Sort by start and compare each interval with the last merged interval. Overlap if next.start <= last.end; merged end is max(last.end,next.end). Otherwise append a new interval. O(N log N) time, chosen sort's auxiliary workspace, and O(N) output storage.
**Coach only - checks:** `[[1,10],[2,3]]` -> `[[1,10]]`; `[[1,4],[2,3],[4,6]]` -> `[[1,6]]`; `[[1,3],[1,5]]` -> `[[1,5]]`. Do not compare only with the preceding original interval. Follow-up: minimum meeting rooms or inserting one interval.

## C13. LRU Cache

**Level:** Medium.
**Prompt:** Implement a fixed-capacity cache with get(key) and put(key,value). Evict the least recently used entry when inserting past capacity.
**Example:** Capacity `2`: put(1,1), put(2,2), get(1) -> `1`, put(3,3), get(2) -> `-1`.
**Contract:** Positive capacity. Missing get returns -1. Successful reads and updates refresh recency. Both operations must be O(1) on average.
**Coach only - first hint:** Which structure finds an entry quickly, and which can remove or move that known entry quickly?
**Coach only - reference:** Hash map key -> node plus a doubly linked recency list. Dummy head/tail simplify boundaries; remove-and-reinsert on a hit or update. Eviction removes the least recent node and its map entry together. O(capacity) storage. An access-ordered standard library implementation is acceptable if allowed; ask the learner to explain the manual invariant.
**Coach only - checks:** Repeated update does not grow size; updated keys become recent; capacity one. Follow-ups: locking, TTL, byte-based limits, LFU, then D8 distributed cache.

## C14. Top K Frequent Elements

**Level:** Medium.
**Prompt:** Return the K distinct integer values occurring most often in an array.
**Example:** `[1,2,2,2,3,5,5]`, K `2` -> `[2,5]`.
**Contract:** `1 <= K <= distinct values`; the selected set is unique; result order is arbitrary. Values may be zero or negative. Aim for better than sorting all input values.
**Coach only - first hint:** After counting frequencies, how can you retain only the K strongest candidates?
**Coach only - reference:** Frequency map plus size-K min-heap gives expected O(N+U*log(K+1)) time and O(U+K) space for U distinct values. Fill before comparing the root; replace only a weaker winner. Frequency buckets indexed 1..N, each holding a list, give expected O(N) time and O(N) space. Scan downward and collect K values, not K buckets.
**Coach only - checks:** `[1,2,2,2,3,5,5]`, K `1` -> `[2]`; `[0,0,-1]`, K `1` -> `[0]`; `[1,1,2,2,3]`, K `2` -> `[1,2]`. K is not a frequency threshold. Follow-up: streaming approximation versus exact counts.

## C15. Letter Combinations of a Phone Number

**Level:** Medium.
**Prompt:** Return all letter strings corresponding to an input's phone keypad digits.
**Example:** `"23"` -> `["ad","ae","af","bd","be","bf","cd","ce","cf"]`.
**Contract:** Only digits 2..9; 2=abc, 3=def, 4=ghi, 5=jkl, 6=mno, 7=pqrs, 8=tuv, 9=wxyz. Empty input returns `[]`. Output order is arbitrary.
**Coach only - first hint:** After choosing a letter for one position, what smaller choice problem remains?
**Coach only - reference:** Backtrack by position, choose a matching letter, recurse, then undo the choice; save only complete strings. Iterative product expansion is also valid. Worst-case O(N*4^N) time including output construction, O(N) recursion/working space excluding output.
**Coach only - checks:** `""` -> `[]`, not `[""]`; `"7"` -> four strings. Do not mutate a stored output buffer on later recursion. Follow-ups: subsets, permutations, or generate parentheses.

## C16. Subarray Sum Equals K

**Level:** Medium.
**Prompt:** Count nonempty contiguous subarrays whose values sum to K.
**Example:** `[1,1,1]`, K `2` -> `2`; `[1,2,3]`, K `3` -> `2`.
**Contract:** Negative values and zero are allowed. Empty input returns zero. Distinct index ranges are separate results. Return the count, not the ranges.
**Coach only - first hint:** How does subtracting two earlier running totals describe a range sum?
**Coach only - reference:** Running prefix sum S plus frequency map of prior prefixes. Seed count(0)=1; add count(S-K) to the answer before incrementing count(S). Expected O(N) time, O(N) auxiliary space. Use suitably wide sums and counts for the chosen bounds.
**Coach only - checks:** `[0,0]`, K `0` -> `3`; `[-1,1]`, K `0` -> `1`; `[]` -> `0`. Negative inputs invalidate the usual monotone-sum sliding window. Inserting the current prefix before querying can incorrectly count empty ranges.

## C17. Minimum Difficulty of a Job Schedule

**Level:** Hard.
**Prompt:** Split jobs in their given order across exactly D days, with at least one job per day. A day's cost is its hardest job. Minimize the sum of daily costs.
**Example:** `[6,5,4,3,2,1]`, D `2` -> `7`; `[9,9,9]`, D `4` -> `-1`.
**Contract:** Nonnegative job difficulties; up to 300 jobs and 10 days; positive D. Preserve job order; each day takes a contiguous group. Return -1 if jobs are fewer than days.
**Coach only - first hint:** If you choose the final day's first job, which smaller schedule must already be optimal?
**Coach only - reference:** DP state: minimum cost for first i jobs in d days. Try every legal last-day boundary; scan backward while maintaining that chunk's maximum. One-day base is a prefix maximum. O(D*N^2) time; O(N) auxiliary space with rolling rows. Memoized recursion is equally acceptable at these bounds.
**Coach only - checks:** `[1,1,1]`, D `3` -> `3`; D `1` -> maximum job; impossible cases. The last day's maximum is over its chunk, not the entire prefix. Keep enough jobs for remaining days.

## C18. Maximum Subarray

**Level:** Medium.
**Prompt:** Return the largest sum of a nonempty contiguous subarray.
**Example:** `[-2,1,-3,4,-1,2,1,-5,4]` -> `6`, from `[4,-1,2,1]`.
**Contract:** Nonempty array, including all-negative inputs. Return the sum; adjacency and at least one selected element are required.
**Coach only - first hint:** At the current number, is starting fresh better than extending the best subarray ending one position earlier?
**Coach only - reference:** DP endingHere[i]=max(nums[i],endingHere[i-1]+nums[i]); the answer is the maximum of those states. Compress to currentSum and global best, both initialized to the first value. O(N) time, O(1) auxiliary space. An O(N)-space state array plus final scan is a correct intermediate solution.
**Coach only - checks:** `[4,-10,5]` -> `5` exposes extending the global best and skipping the middle; `[-5,4]` -> `4` exposes never restarting; `[-5,-2,-8]` -> `-2` exposes zero initialization. `[4,-1,2,1]` -> `6` disproves stopping at the first decrease. Follow-up: return indices or a circular variant.