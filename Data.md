import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.node.ArrayNode;
import com.fasterxml.jackson.databind.node.ObjectNode;

import java.io.IOException;
import java.util.Comparator;
import java.util.Iterator;
import java.util.stream.StreamSupport;

public class JsonSorter {

    public static String sortJson(String json) throws IOException {
        ObjectMapper mapper = new ObjectMapper();
        JsonNode root = mapper.readTree(json);
        sortJsonNode(root);
        return mapper.writerWithDefaultPrettyPrinter().writeValueAsString(root);
    }

    private static void sortJsonNode(JsonNode node) {
        if (node.isObject()) {
            ObjectNode objectNode = (ObjectNode) node;
            ObjectNode sortedNode = objectNode.objectNode();
            StreamSupport.stream(objectNode.fieldNames().spliterator(), false)
                    .sorted()
                    .forEach(fieldName -> {
                        JsonNode fieldValue = objectNode.get(fieldName);
                        sortJsonNode(fieldValue);
                        sortedNode.set(fieldName, fieldValue);
                    });
            objectNode.removeAll();
            objectNode.setAll(sortedNode);
        } else if (node.isArray()) {
            ArrayNode arrayNode = (ArrayNode) node;
            for (int i = 0; i < arrayNode.size(); i++) {
                sortJsonNode(arrayNode.get(i));
            }
            if (arrayNode.size() > 0 && arrayNode.get(0).isObject()) {
                arrayNode.sort(Comparator.comparing(o -> {
                    if (o.has("@id")) {
                        return o.get("@id").asText();
                    } else {
                        Iterator<String> fieldNames = o.fieldNames();
                        return fieldNames.hasNext() ? fieldNames.next() : "";
                    }
                }));
            }
        }
    }

    public static void main(String[] args) throws IOException {
        String json = "{\n" +
                "  \"operationStatus\": {\n" +
                "    \"statusCode\": \"Success\"\n" +
                "  },\n" +
                "  \"TravACORD\": {\n" +
                "    \"PersPolicyQuote\": {\n" +
                "      \"Coverage Package\": [\n" +
                "        {\n" +
                "          \"@id\": \"Pkg2\",\n" +
                "          \"PkgType\": \"DEFAULT\"\n" +
                "        },\n" +
                "        {\n" +
                "          \"@id\": \"Pkg1\",\n" +
                "          \"PkgType\": \"DEFAULT\"\n" +
                "        }\n" +
                "      ],\n" +
                "      \"PersPolicyTransResult\": [\n" +
                "        {\n" +
                "          \"@PkgRef\": \"Pkg2\",\n" +
                "          \"PkgType\": \"first\"\n" +
                "        },\n" +
                "        {\n" +
                "          \"@PkgRef\": \"Pkg1\",\n" +
                "          \"PkgType\": \"second\"\n" +
                "        }\n" +
                "      ],\n" +
                "      \"Supplemental ProcessInfo\": {\n" +
                "        \"ProcessItem\": [\n" +
                "          {\n" +
                "            \"@ApplEntityCd\": \"STRATUI\",\n" +
                "            \"@ItemCd\": \"ADDLINT\"\n" +
                "          },\n" +
                "          {\n" +
                "            \"@ApplEntityCd\": \"SRS\",\n" +
                "            \"@ItemCd\": \"RATINGINFO\"\n" +
                "          }\n" +
                "        ]\n" +
                "      }\n" +
                "    }\n" +
                "  }\n" +
                "}";

        String sortedJson = sortJson(json);
        System.out.println(sortedJson);
    }
}

