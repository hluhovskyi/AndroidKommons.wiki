### fun SharedPreferences.save(key: String, value: String, force: Boolean = false)

### fun SharedPreferences.save(key: String, value: Boolean, force: Boolean = false)

### fun SharedPreferences.save(key: String, value: Int, force: Boolean = false)

### fun SharedPreferences.save(key: String, value: Long, force: Boolean = false)

### fun SharedPreferences.save(key: String, value: Float, force: Boolean = false)

### fun SharedPreferences.save(key: String, value: Set<String>, force: Boolean = false)

### fun PreferencesDelegates.int(defaultValue: Int = 0, key: String? = null): IntPreferencesProperty

### fun PreferencesDelegates.float(defaultValue: Float = 0f, key: String? = null): FloatPreferencesProperty

### fun PreferencesDelegates.string(defaultValue: String = "", key: String? = null): StringPreferencesProperty

### fun PreferencesDelegates.boolean(defaultValue: Boolean = false, key: String? = null): BooleanPreferencesProperty

### fun PreferencesDelegates.date(defaultValue: Long = 0, key: String? = null): DatePreferencesProperty

### fun cPreferencesDelegates.alendar(defaultValue: Long = 0, key: String? = null): CalendarPreferencesProperty

### fun <T> PreferencesDelegates.custom(defaultValue: T, key: String? = null, mapperFrom: (String) -> T): CustomPreferencesProperty<T>

### fun <T> PreferencesDelegates.custom(defaultValue: T, key: String? = null, mapperFrom: (String) -> T, mapperTo: (T) -> String): CustomPreferencesProperty<T>