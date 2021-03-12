## 区块

### 结构

- `LedgerBlock`: 

```java
@DataContract(code = DataCodes.BLOCK)
public interface LedgerBlock extends BlockBody {

	/**
	 * 区块哈希；
	 */
	@DataField(order = 1, primitiveType = PrimitiveType.BYTES)
	HashDigest getHash();

}
```

- `BlockBody`: 

```java
@DataContract(code= DataCodes.BLOCK_BODY)
public interface BlockBody extends  LedgerDataSnapshot{
	
	@DataField(order=2, primitiveType = PrimitiveType.BYTES)
	HashDigest getPreviousHash();

	@DataField(order=3, primitiveType = PrimitiveType.BYTES)
	HashDigest getLedgerHash();

	@DataField(order=4, primitiveType= PrimitiveType.INT64)
	long getHeight();

	@DataField(order=5, primitiveType = PrimitiveType.BYTES)
	HashDigest getTransactionSetHash();
	
	@DataField(order=6, primitiveType = PrimitiveType.INT64)
	long getTimestamp();
}
```

- `LedgerDataSnapshot`: 

```java
@DataContract(code=DataCodes.DATA_SNAPSHOT)
public interface LedgerDataSnapshot {

	@DataField(order=1, primitiveType = PrimitiveType.BYTES)
	HashDigest getAdminAccountHash();

	@DataField(order=2, primitiveType = PrimitiveType.BYTES)
	HashDigest getUserAccountSetHash();
	
	@DataField(order=3, primitiveType = PrimitiveType.BYTES)
	HashDigest getDataAccountSetHash();
	
	@DataField(order=4, primitiveType = PrimitiveType.BYTES)
	HashDigest getContractAccountSetHash();
	
	@DataField(order=5, primitiveType = PrimitiveType.BYTES)
	HashDigest getSystemEventSetHash();
	
	@DataField(order=6, primitiveType = PrimitiveType.BYTES)
	HashDigest getUserEventSetHash();
}
```