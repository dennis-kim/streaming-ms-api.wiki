
<pre>

<code>

CREATE TABLE `comment` (
  `comment_id` int NOT NULL AUTO_INCREMENT,
  `message` varchar(255) DEFAULT '',
  `create_date` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`comment_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
</code>


</pre>