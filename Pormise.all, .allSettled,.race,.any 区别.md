## Promise.all, Promise.allSettled, Promise.race, Promise.any 区别

Promise.all
- 在全部成功时才返回，返回一个包含所有Pormise结果的数组
- 一旦有任何一个reject,立即返回reject的结果
- 结果数组的顺序与传入的Promise数组的顺序相同

Promise.allSettled
- 全部完成时返回（无论成功或者失败）
- 返回结果会以包含每个promise结果的对象数组形式（每个对象具有status和value属性）

Promise.race
- 第一个完成的 （无论成功或者失败）
- 可能返回成功，也可能返回失败
- 就像赛跑，谁先跑到终点算谁

Promise.any
- 第一个成功的
- 忽略所有失败，直到有成功
- 全部失败才抛出AggregateError