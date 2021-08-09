1. KV并发写入

`JD Chain`在写入`kv`时要求填写当前最高数据版本`version`信息，也就是在写入`kv`前需要查询一下最新的数据版本，无法满足并发情况。解决方案是在合约方法中通过上下文`getUncommittedLedger`访问账本运行时所有待提交数据获取最新数据版本，再写入数据的方式。代码参考：https://github.com/blockchain-jd-com/jdchain/blob/76f8eda3eae27d83a169c183c237f775ab9938b7/samples/contract-samples/src/main/java/com/jdchain/samples/contract/SampleContractImpl.java#L28

事件并发发布类似