# Highlevel Gerrit architecture logic
```mermaid 
graph TD
user
tester
subgraph Telegram
	bot#1
	bot#2
end
subgraph GitHub
	subgraph branches
		dev	
		main
	end
	subgraph actions
		deploy
		linter
		postman_data[postman data]
	end
	
end
subgraph Digital Ocean
	subgraph production
		subgraph rb1[rasa bot]
		a[rasa core] --> b[action server]
		end
		a --> id[(Postgre Db)]
	end
	subgraph testing
		subgraph rb2[rasa bot]
			c[rasa core] -.- d[action server]
		end
	end
end

subgraph keboola
	subgraph main_flow
		transformation --> id2[(SnowFlake Db)]
	end
end
subgraph PowerBI
	Dashboard
end
user --> bot#1
tester -.- bot#2
bot#2 -...- c
bot#1 ----> production
dev -----> testing
main ----> production
id ---> keboola
id2 --> PowerBI
```