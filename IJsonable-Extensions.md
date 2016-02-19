string ToSerialize(this IJsonable item) => JsonConvert.SerializeObject(item);
void ToDeserializeAndLoad<T>(this IJsonable item, ref T itemToLoad, string json) where T : IJsonable
T ToDeserialize<T>(this IJsonable item, string json) where T : IJsonable